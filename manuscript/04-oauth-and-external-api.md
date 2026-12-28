# Chapter 4. Real data: OAuth and the external API

Your tool from the previous chapter works, but it lies: it returns made-up data. Now we'll make it honest. For that we need to pull the user's real data from an external service —in our example, a physical-activity data platform like Garmin— and for that we need their permission. The standard way to request that permission, without ever seeing the user's password, is called **OAuth**.

## OAuth explained from scratch

Imagine you hire someone to pick up a package for you at the post office. You don't give them the keys to your house; you give them a **signed authorization** that says "this person may pick up my package, only that, and until such a date." OAuth is exactly that, but between applications.

When your app wants to read a user's Garmin data, it doesn't ask for their Garmin username and password (that would be like handing over the house keys). Instead, the user signs in **at Garmin**, approves some specific permissions, and Garmin gives your app an authorization: an **access token** (to read data) and a **refresh token** (to renew the permission when the first one expires).

The specific flow we'll use is called *authorization code* and has this choreography:

![The OAuth dance: how your app gets permission to read the user's data without seeing their password.](oauth-flow.png)

> **Note.** In this chapter Garmin is an example. Health-data providers usually require an application and an approval before giving you access, and each has its own addresses, permissions, and variants of OAuth. The addresses you'll see here are placeholders: replace them with the ones in your provider's documentation.

## Register your app with the provider

Before writing code, go to the provider's developer portal and **register your application**. It will ask for a *redirect URI* (where to return after consent) and give you two secrets: a **client ID** and a **client secret**. Store them in your `.env` file, never in the code:

```ini
GARMIN_CLIENT_ID=xxxxxxxx
GARMIN_CLIENT_SECRET=yyyyyyyy
GARMIN_REDIRECT_URI=http://localhost:8000/oauth/garmin/callback
GARMIN_TOKEN_URL=https://provider.example/oauth/token
GARMIN_API_URL=https://provider.example/api
```

And reflect them in `config/services.php`, where Laravel expects external-service configuration:

```php
'garmin' => [
    'client_id' => env('GARMIN_CLIENT_ID'),
    'client_secret' => env('GARMIN_CLIENT_SECRET'),
    'redirect' => env('GARMIN_REDIRECT_URI'),
    'token_url' => env('GARMIN_TOKEN_URL'),
    'api_url' => env('GARMIN_API_URL'),
],
```

> **Careful.** The `client secret` is like the master password of your integration. If it leaks (for example, by accidentally pushing it to a public repo), anyone can impersonate your app. That's why it lives in `.env`, which your `.gitignore` already excludes. This is the same secrets discipline you saw in Chapter 2, now with something genuinely valuable.

## The two routes of the flow

You need two routes: one that **starts** the dance (redirects the user to the provider) and a **callback** one (receives the code and exchanges it for tokens). In `routes/web.php`:

```php
use App\Http\Controllers\GarminOAuthController;

Route::middleware('auth')->group(function () {
    Route::get('/oauth/garmin/redirect', [GarminOAuthController::class, 'redirect']);
    Route::get('/oauth/garmin/callback', [GarminOAuthController::class, 'callback']);
});
```

The `middleware('auth')` matters: you're going to store tokens **in someone's name**, so that someone must be signed in to your app. If you created the project without a starter kit, this is the time to add user registration and login.

Laravel has **Socialite**, an official library that tames OAuth. Install it with `composer require laravel/socialite`. For providers like Google or GitHub it already includes the "driver"; for others, like the one in this example, you have to add it: first check whether the community has published one and, if not, write a class that extends `AbstractProvider` with the provider's addresses. The controller's shape, without tying us to a specific provider, is:

```php
public function redirect()
{
    // Send the user to the provider's login/consent screen.
    return Socialite::driver('garmin')
        ->scopes(['activity:read', 'sleep:read'])
        ->redirect();
}

public function callback(Request $request)
{
    // The provider returned here with a "code"; Socialite swaps it for tokens.
    $garminUser = Socialite::driver('garmin')->user();

    // Store the tokens tied to our app's authenticated user.
    GarminToken::updateOrCreate(
        ['user_id' => auth()->id()],
        [
            'access_token'  => $garminUser->token,
            'refresh_token' => $garminUser->refreshToken,
            'expires_at'    => now()->addSeconds($garminUser->expiresIn),
        ],
    );

    return redirect('/')->with('status', 'Garmin connected!');
}
```

## Store the tokens safely

The tokens need a table. Create a migration:

```bash
$ php artisan make:migration create_garmin_tokens_table
```

And define the key columns:

```php
Schema::create('garmin_tokens', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();
    $table->text('access_token');
    $table->text('refresh_token');
    $table->timestamp('expires_at');
    $table->timestamps();
});
```

In the model, encrypt the tokens at rest so that, even if someone accesses the database, they aren't readable:

```php
class GarminToken extends Model
{
    protected $fillable = ['user_id', 'access_token', 'refresh_token', 'expires_at'];

    protected $casts = [
        'access_token'  => 'encrypted',
        'refresh_token' => 'encrypted',
        'expires_at'    => 'datetime',
    ];
}
```

Laravel's `encrypted` cast does the heavy lifting: it stores them encrypted and returns them decrypted when you read them. One line, a big security win.

## Refresh the token before it expires

Access tokens expire (sometimes within an hour). If you try to use an expired one, the API rejects you. The solution is a small service that, before each call, checks whether the token is about to expire and, if so, renews it with the refresh token —leaving a **safety margin** so you don't hit the exact limit:

```php
class GarminTokenService
{
    public function validAccessTokenFor(User $user): string
    {
        $token = $user->garminToken;

        if ($token === null) {
            throw new GarminTokenExpired('The user has not connected their account.');
        }

        // Safety margin: renew 5 minutes before the actual expiration.
        if ($token->expires_at->isBefore(now()->addMinutes(5))) {
            $this->refresh($token);
        }

        return $token->access_token;
    }

    protected function refresh(GarminToken $token): void
    {
        $response = Http::asForm()->post(config('services.garmin.token_url'), [
            'grant_type'    => 'refresh_token',
            'refresh_token' => $token->refresh_token,
            'client_id'     => config('services.garmin.client_id'),
            'client_secret' => config('services.garmin.client_secret'),
        ]);

        if ($response->failed()) {
            // The refresh token can die too: we must ask for reconnection.
            throw new GarminTokenExpired('The account must be reconnected.');
        }

        $token->update([
            'access_token'  => $response->json('access_token'),
            // Some providers don't send a new refresh token: keep the current one.
            'refresh_token' => $response->json('refresh_token', $token->refresh_token),
            'expires_at'    => now()->addSeconds($response->json('expires_in')),
        ]);
    }
}
```

For `$user->garminToken` to exist, add the relationship to the `User` model:

```php
public function garminToken()
{
    return $this->hasOne(GarminToken::class);
}
```

And create the exception with `php artisan make:exception GarminTokenExpired`. It's no minor detail: when even the refresh fails, the only way out is to politely ask the user to reconnect. Handling that case —instead of failing silently— is the difference between a toy integration and a production one.

## Who is asking?

One piece is missing. In Chapter 3 anyone could call your MCP server, because the data was made up. Now the tool will read the data **of a specific person**, so the server must know who is calling and reject anyone who doesn't identify themselves.

Notice that these are two different permissions, and they're easy to confuse:

- The one the user gives **your app** to read their data at the provider. That's what you just built.
- The one the user gives **the assistant** to use your app on their behalf. That's what is missing.

For development, a personal **Sanctum** token is enough. Install it:

```bash
$ php artisan install:api
```

Add the `HasApiTokens` trait (from `Laravel\Sanctum`) to your `User` model and protect the route in `routes/ai.php`:

```php
Mcp::web('/mcp/fitpulse', FitPulseServer::class)
    ->middleware(['auth:sanctum', 'throttle:60,1']);
```

With that, a call without a token gets a `401`, and nobody can make more than 60 per minute. Create a token for your user with `$user->createToken('mcp')->plainTextToken` and send it from your client in the `Authorization: Bearer ...` header.

> **Note.** Once your app is public you can't ask people to copy tokens around. For that, `laravel/mcp` integrates with **Laravel Passport**: `Mcp::oauthRoutes()` registers the routes it needs, and the assistant opens a screen where the user accepts the connection. It's the same OAuth dance with the roles swapped: now the provider is you.

## Close the loop: real data in your tool

Go back to the `LatestActivity` tool from Chapter 3 and replace the sample data with a real call, using the user's valid token. Import `App\Services\GarminTokenService` and the `Http` facade too:

```php
public function handle(
    Request $request,
    GarminTokenService $tokens,
): Response|ResponseFactory {
    $request->validate(['days' => 'integer|min:1|max:90']);

    $response = Http::withToken($tokens->validAccessTokenFor($request->user()))
        ->get(config('services.garmin.api_url') . '/activities/latest', [
            'days' => $request->integer('days', 7),
        ]);

    if ($response->failed()) {
        return Response::error(
            'I could not read your activities. Try again in a few minutes.'
        );
    }

    $activity = $response->json();

    return Response::make(Response::text(
        "Your most recent activity was: {$activity['type']}, "
        . "{$activity['distance_km']} km."
    ))->withStructuredContent($activity);
}
```

Look at the error case: if the provider fails, the tool **says so**. If it returned empty data, the assistant could fill the gap with an invented answer.

Ask the assistant again *"how was my last workout?"*. This time the answer is real.

## Chapter summary

- **OAuth** lets your app read the user's data without seeing their password: you get an *access token* and a *refresh token*.
- You registered the app with the provider, stored its secrets in `.env`, and created the **redirect** and **callback** routes.
- You stored the tokens **encrypted** with Laravel's `encrypted` cast.
- You built a service that **refreshes the token with a safety margin** and handles the case where the refresh also expires (`GarminTokenExpired` → ask to reconnect).
- You protected your MCP server so it knows **who is asking**: Sanctum for development, Passport once it's public.
- You wired it all into your MCP tool: it now returns real data, and says so when it can't.

In **Chapter 5** we make the leap to real AI inside your app: we'll call an LLM to turn this data into a warm summary, and build the first proactive *digest*.
