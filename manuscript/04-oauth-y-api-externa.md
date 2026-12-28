# Capítulo 4. Datos reales: OAuth y la API externa

Tu herramienta del capítulo anterior funciona, pero miente: devuelve datos inventados. Ahora la haremos honesta. Para eso necesitamos traer datos reales del usuario desde un servicio externo —en nuestro ejemplo, una plataforma de datos de actividad física como Garmin— y para eso necesitamos su permiso. La forma estándar de pedir ese permiso, sin llegar a ver la contraseña del usuario, se llama **OAuth**.

## OAuth explicado desde cero

Imagina que contratas a alguien para que recoja un paquete tuyo en una oficina de correos. No le das las llaves de tu casa; le das una **autorización firmada** que dice "esta persona puede recoger mi paquete, solo eso, y hasta tal fecha". OAuth es exactamente eso, pero entre aplicaciones.

Cuando tu app quiere leer los datos de Garmin de un usuario, no le pide su usuario y contraseña de Garmin (eso sería como darle las llaves de la casa). En su lugar, el usuario inicia sesión **en Garmin**, aprueba unos permisos concretos, y Garmin le entrega a tu app una autorización: un **access token** (para leer datos) y un **refresh token** (para renovar el permiso cuando el primero caduque).

El flujo concreto que usaremos se llama *authorization code* y tiene esta coreografía:

![El baile de OAuth: cómo tu app obtiene permiso para leer los datos del usuario sin ver su contraseña.](flujo-oauth.png)

> **Nota.** En este capítulo Garmin es un ejemplo. Los proveedores de datos de salud suelen exigir una solicitud y una aprobación antes de darte acceso, y cada uno tiene sus propias direcciones, permisos y variantes de OAuth. Las direcciones que verás aquí son de muestra: sustitúyelas por las de la documentación del tuyo.

## Registra tu app en el proveedor

Antes de escribir código, ve al portal de desarrolladores del proveedor y **registra tu aplicación**. Te pedirá una *redirect URI* (a dónde volver tras el consentimiento) y te dará dos secretos: un **client ID** y un **client secret**. Guárdalos en tu archivo `.env`, nunca en el código:

```ini
GARMIN_CLIENT_ID=xxxxxxxx
GARMIN_CLIENT_SECRET=yyyyyyyy
GARMIN_REDIRECT_URI=http://localhost:8000/oauth/garmin/callback
GARMIN_TOKEN_URL=https://proveedor.example/oauth/token
GARMIN_API_URL=https://proveedor.example/api
```

Y refléjalos en `config/services.php`, que es donde Laravel espera la configuración de servicios externos:

```php
'garmin' => [
    'client_id' => env('GARMIN_CLIENT_ID'),
    'client_secret' => env('GARMIN_CLIENT_SECRET'),
    'redirect' => env('GARMIN_REDIRECT_URI'),
    'token_url' => env('GARMIN_TOKEN_URL'),
    'api_url' => env('GARMIN_API_URL'),
],
```

> **Cuidado.** El `client secret` es como la contraseña maestra de tu integración. Si se filtra (por ejemplo, subiéndolo por error a un repo público), cualquiera puede suplantar a tu app. Por eso vive en `.env`, que tu `.gitignore` ya excluye. Esta es la misma disciplina de secretos que viste en el capítulo 2, ahora con algo valioso de verdad.

## Las dos rutas del flujo

Necesitas dos rutas: una que **inicia** el baile (redirige al usuario al proveedor) y otra de **callback** (recibe el código y lo canjea por tokens). En `routes/web.php`:

```php
use App\Http\Controllers\GarminOAuthController;

Route::middleware('auth')->group(function () {
    Route::get('/oauth/garmin/redirect', [GarminOAuthController::class, 'redirect']);
    Route::get('/oauth/garmin/callback', [GarminOAuthController::class, 'callback']);
});
```

El `middleware('auth')` importa: vas a guardar tokens **a nombre de alguien**, así que ese alguien debe haber iniciado sesión en tu app. Si creaste el proyecto sin kit de inicio, este es el momento de añadir el registro y el acceso de usuarios.

Laravel tiene **Socialite**, una librería oficial que domestica OAuth. Instálala con `composer require laravel/socialite`. Para proveedores como Google o GitHub ya trae el "driver"; para otros, como el de este ejemplo, hay que añadirlo: busca primero si la comunidad ya lo publicó y, si no, escribe una clase que extienda `AbstractProvider` con las direcciones del proveedor. El esquema del controlador, sin atarnos a un proveedor concreto, es:

```php
public function redirect()
{
    // Manda al usuario a la pantalla de login/consentimiento del proveedor.
    return Socialite::driver('garmin')
        ->scopes(['activity:read', 'sleep:read'])
        ->redirect();
}

public function callback(Request $request)
{
    // El proveedor nos devolvió aquí con un "code"; Socialite lo canjea por tokens.
    $garminUser = Socialite::driver('garmin')->user();

    // Guardamos los tokens asociados al usuario autenticado de nuestra app.
    GarminToken::updateOrCreate(
        ['user_id' => auth()->id()],
        [
            'access_token'  => $garminUser->token,
            'refresh_token' => $garminUser->refreshToken,
            'expires_at'    => now()->addSeconds($garminUser->expiresIn),
        ],
    );

    return redirect('/')->with('status', '¡Garmin conectado!');
}
```

## Guarda los tokens de forma segura

Los tokens necesitan una tabla. Crea una migración:

```bash
$ php artisan make:migration create_garmin_tokens_table
```

Y define las columnas clave:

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

En el modelo, cifra los tokens en reposo para que, incluso si alguien accede a la base de datos, no sean legibles:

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

El *cast* `encrypted` de Laravel hace el trabajo pesado: los guarda cifrados y te los devuelve descifrados cuando los lees. Una línea, una gran mejora de seguridad.

## Refresca el token antes de que caduque

Los access token expiran (a veces en una hora). Si intentas usar uno vencido, la API te rechaza. La solución es un pequeño servicio que, antes de cada llamada, comprueba si el token está por caducar y, si es así, lo renueva con el refresh token —dejando un **margen de seguridad** para no llegar justo al límite:

```php
class GarminTokenService
{
    public function validAccessTokenFor(User $user): string
    {
        $token = $user->garminToken;

        if ($token === null) {
            throw new GarminTokenExpired('El usuario no ha conectado su cuenta.');
        }

        // Margen de seguridad: renovamos 5 minutos antes de la expiración real.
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
            // El refresh token también puede morir: hay que pedir reconexión.
            throw new GarminTokenExpired('Hay que volver a conectar la cuenta.');
        }

        $token->update([
            'access_token'  => $response->json('access_token'),
            // Algunos proveedores no envían un refresh token nuevo: conserva el actual.
            'refresh_token' => $response->json('refresh_token', $token->refresh_token),
            'expires_at'    => now()->addSeconds($response->json('expires_in')),
        ]);
    }
}
```

Para que `$user->garminToken` exista, añade la relación en el modelo `User`:

```php
public function garminToken()
{
    return $this->hasOne(GarminToken::class);
}
```

Y crea la excepción con `php artisan make:exception GarminTokenExpired`. No es un detalle menor: cuando ni el refresh funciona, la única salida es pedirle amablemente al usuario que vuelva a conectar. Manejar ese caso —en lugar de fallar en silencio— es la diferencia entre una integración de juguete y una de producción.

## ¿Quién está preguntando?

Falta una pieza. En el capítulo 3 cualquiera podía llamar a tu servidor MCP, porque los datos eran inventados. Ahora la herramienta va a leer datos **de una persona concreta**, así que el servidor debe saber quién llama y rechazar a quien no se identifique.

Fíjate en que son dos permisos distintos, y es fácil confundirlos:

- El que el usuario da a **tu app** para leer sus datos en el proveedor. Es lo que acabas de construir.
- El que el usuario da al **asistente** para usar tu app en su nombre. Es lo que falta.

Para desarrollar, basta con un token personal de **Sanctum**. Instálalo:

```bash
$ php artisan install:api
```

Añade el *trait* `HasApiTokens` (de `Laravel\Sanctum`) a tu modelo `User` y protege la ruta en `routes/ai.php`:

```php
Mcp::web('/mcp/fitpulse', FitPulseServer::class)
    ->middleware(['auth:sanctum', 'throttle:60,1']);
```

Con eso, una llamada sin token recibe un `401`, y nadie puede hacer más de 60 por minuto. Crea un token para tu usuario con `$user->createToken('mcp')->plainTextToken` y envíalo desde tu cliente en la cabecera `Authorization: Bearer ...`.

> **Nota.** Cuando tu app sea pública no puedes pedir a la gente que copie tokens. Para eso `laravel/mcp` se integra con **Laravel Passport**: `Mcp::oauthRoutes()` registra las rutas necesarias, y el asistente abre una pantalla donde el usuario acepta la conexión. Es el mismo baile de OAuth, con un cambio de papeles: ahora el proveedor eres tú.

## Cierra el círculo: datos reales en tu herramienta

Vuelve a la herramienta `LatestActivity` del capítulo 3 y sustituye los datos de ejemplo por una llamada real, con el token válido del usuario. Importa también `App\Services\GarminTokenService` y la fachada `Http`:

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
            'No pude leer tus actividades. Inténtalo en unos minutos.'
        );
    }

    $activity = $response->json();

    return Response::make(Response::text(
        "Tu actividad más reciente fue: {$activity['type']}, "
        . "{$activity['distance_km']} km."
    ))->withStructuredContent($activity);
}
```

Mira el caso de error: si el proveedor falla, la herramienta **lo dice**. Si devolviera datos vacíos, el asistente podría rellenar el hueco con una respuesta inventada.

Vuelve a preguntarle al asistente *"¿cómo fue mi último entrenamiento?"*. Esta vez la respuesta es real.

## Resumen del capítulo

- **OAuth** deja que tu app lea datos del usuario sin ver su contraseña: obtienes un *access token* y un *refresh token*.
- Registraste la app en el proveedor, guardaste sus secretos en `.env` y creaste las rutas de **redirect** y **callback**.
- Guardaste los tokens **cifrados** con el cast `encrypted` de Laravel.
- Construiste un servicio que **refresca el token con margen de seguridad** y maneja el caso en que el refresh también expira (`GarminTokenExpired` → pedir reconexión).
- Protegiste tu servidor MCP para saber **quién pregunta**: Sanctum para desarrollar, Passport cuando sea público.
- Conectaste todo a tu herramienta MCP: ahora devuelve datos reales, y avisa cuando no puede.

En el **Capítulo 5** damos el salto a la IA de verdad dentro de tu app: llamaremos a un LLM para convertir estos datos en un resumen cálido, y construiremos el primer *digest* proactivo.
