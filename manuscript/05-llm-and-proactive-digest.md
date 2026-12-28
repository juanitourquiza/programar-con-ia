# Chapter 5. Real AI: the LLM and the proactive digest

So far, your app responds when asked. In this chapter it learns to **speak** (to turn cold data into warm language using a language model) and to **reach out** (to do work on its own, without anyone asking). That second leap —from reactive to proactive— is, for many AI-native products, the difference between "curious" and "indispensable."

## Two AIs, don't confuse them

Recall the anatomy from Chapter 1. There are two places where AI appears:

- The **user's assistant** (Claude, ChatGPT…), which you don't control and which calls your tools.
- The **LLM API your app calls on its own**, which you do control and program.

This chapter is about the second. Your app will use a language model as an internal tool, just as it uses a database: it sends data, asks for text, receives the answer.

## Calling a model from your code

Laravel has an official *AI SDK* that offers a single interface across providers (OpenAI, Anthropic, Gemini, and others). Install it and publish its configuration:

```bash
$ composer require laravel/ai
$ php artisan vendor:publish --provider="Laravel\Ai\AiServiceProvider"
$ php artisan migrate
```

Store your provider's key in `.env` (for example, `ANTHROPIC_API_KEY` or `OPENAI_API_KEY`) and choose your default provider in `config/ai.php`. The shape is simple: you give fixed **instructions**, send a *prompt*, and receive text.

```php
use function Laravel\Ai\agent;

$summary = (string) agent(
    instructions: 'You are a warm, motivating coach.',
)->prompt($prompt);
```

The SDK calls this an **agent**: a model with instructions and, if you want, tools of its own. A summary doesn't need tools. If you prefer your provider's client, the pattern is identical: build a prompt, send it, read the answer. What matters isn't the library, it's **the prompt**.

## The prompt matters more than the model

An uncomfortable but liberating lesson: for summarization tasks like this, **the quality of the prompt matters more than the size of the model**. A mid-tier model with an excellent prompt beats a huge one with a lazy prompt. Compare.

Lazy prompt:

> *"Summarize this fitness data."*

Careful prompt:

```php
$prompt = <<<TXT
You are a warm, motivating coach. Using {$user->name}'s data from the last
7 days, write a short summary (4-5 sentences), in the second person, warm
but honest. Highlight ONE positive thing and ONE thing to watch. Do not
invent data that isn't here. Avoid jargon.

Data:
- Average sleep: {$data['sleep_avg']} h
- Average HRV: {$data['hrv_avg']} ms
- Workouts: {$data['workouts']}
- Load vs. previous week: {$data['load_delta']}%
TXT;
```

The difference is enormous: role, tone, length, structure, and a golden rule (*don't invent data*) that reduces hallucinations. Writing good prompts is a product skill, not a trick.

> **With AI.** You can use your copilot to *improve your own prompts*. A good meta-prompt: *"This is the prompt I pass to an LLM to generate a workout summary. Critique it: what's ambiguous, what might make it hallucinate, how would you make it more robust?"*

## From reactive to proactive: the weekly digest

Now the interesting part. Instead of waiting for the user to ask, your app will **send** them a summary by email every week. This *proactive digest* is also your first paid feature: something the free plan doesn't offer.

The full weekly job has this pipeline:

![The proactive digest pipeline: from the scheduler waking up to the email being sent.](digest-pipeline.png)

### A reusable abstraction from day one

Before writing the job, define a service that wraps "generate one athlete's digest." We'll call it `DigestService::forAthlete()`. Why bother? Because later you'll sell a **Coach** plan where a trainer receives the digest of *several* athletes. If the logic lives in `forAthlete()` from today, the Coach plan will be a loop over athletes, not a rewrite.

```php
use function Laravel\Ai\agent;

class DigestService
{
    public function __construct(private GarminTokenService $tokens) {}

    public function forAthlete(User $athlete): string
    {
        $token  = $this->tokens->validAccessTokenFor($athlete);
        $data   = $this->pullLastSevenDays($token);
        $prompt = $this->buildPrompt($athlete, $data);

        return (string) agent(
            instructions: 'You are a warm coach. Do not invent data.',
        )->prompt($prompt);
    }
}
```

The two missing methods are yours: `pullLastSevenDays()` requests the data from the provider, as in Chapter 4, and `buildPrompt()` assembles the careful prompt from before.

> **Note.** When you call an external model, you send your user's data to a third party. Send only what the summary needs (is the full name necessary?) and say so in your privacy policy.

### The scheduled job

Laravel has a *scheduler*: you define tasks and it runs them at the appointed time. Create an Artisan command:

```bash
$ php artisan make:command SendWeeklyDigests
```

Change its signature to `digests:send-weekly`. Its core loops over paying users and, for each, generates and sends the digest —avoiding duplicates with a control table:

```php
public function handle(DigestService $digests): void
{
    User::where('plan', 'pro')->each(function (User $athlete) use ($digests) {
        // Deduplication: if we already sent this week's digest, skip.
        if (UserAlert::sentThisWeek($athlete, 'weekly_digest')) {
            return;
        }

        try {
            $summary = $digests->forAthlete($athlete);
            Mail::to($athlete)->send(new WeeklyDigestMail($summary));
            UserAlert::record($athlete, 'weekly_digest');
        } catch (GarminTokenExpired $e) {
            // If their Garmin disconnected, send a reconnect email instead of failing.
            Mail::to($athlete)->send(new ReconnectGarminMail());
        }
    });
}
```

And you schedule it (in `routes/console.php` or the scheduler), say Mondays at 8:00:

```php
Schedule::command('digests:send-weekly')->weeklyOn(1, '08:00');
```

> **Note.** The `user_alerts` table with `sentThisWeek()` isn't decoration: scheduled jobs sometimes run twice (retries, deployments). Without deduplication, a user would get the same email twice, which is the fastest way to lose their trust.

That control fits in a small model, with a table of two columns (`user_id` and `type`) plus the timestamps:

```php
class UserAlert extends Model
{
    protected $fillable = ['user_id', 'type'];

    public static function sentThisWeek(User $user, string $type): bool
    {
        return static::where('user_id', $user->id)
            ->where('type', $type)
            ->where('created_at', '>=', now()->startOfWeek())
            ->exists();
    }

    public static function record(User $user, string $type): void
    {
        static::create(['user_id' => $user->id, 'type' => $type]);
    }
}
```

It protects you from a second send later on, not from two simultaneous runs. For that, add `->withoutOverlapping()` to the scheduled task. We come back to this problem in Chapter 12.

### Cost under control with batch processing

Generating hundreds of summaries with an LLM costs money. If your digests aren't urgent (and a weekly one isn't), use the provider's **Batch API**: you send all requests together and collect them later, usually at a lower price. It typically requires the provider's own client instead of the *AI SDK*. It's the difference between paying for individual taxis and sharing the bus.

### Validate before scaling

A principle that will save you months: **validate the weekly digest before building daily alerts or WhatsApp delivery**. It's tempting to build all three at once, but if the weekly email summary doesn't stick, the others won't either. Ship one, measure it, learn, and only then expand. To test without waiting until Monday, create a test command that generates a single user's digest:

```bash
$ php artisan digests:test --user=1
```

## Chapter summary

- You distinguished the **two AIs**: the user's assistant and the LLM your app calls on its own.
- You called a model from your code (with Laravel's *AI SDK* or your provider's client) and learned that **the prompt matters more than the model**.
- You made the leap from reactive to **proactive** with a weekly email *digest* —your first paid feature.
- You wrapped the logic in `DigestService::forAthlete()` to reuse it in the future Coach plan.
- You added **deduplication** (`user_alerts`), expired-token handling, the **Batch API** for cost, and a test command.
- You engraved the principle: **validate before scaling**.

In **Chapter 6** we turn this prototype into a product: paid plans with an upgrade trigger that's *felt*, deployment, and security.
