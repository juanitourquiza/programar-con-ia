# Chapter 6. From prototype to product: plans, deployment, and security

You have an app that works on your machine and does something genuinely useful. Turning it into a **product** means three things: that people can pay for it (plans), that it lives on the internet (deployment), and that it doesn't break or expose you (security). This chapter is less code and more judgment; it's the one that separates a weekend project from something you can charge for.

## Plans: the upgrade trigger must be *felt*

The most common mistake in monetizing is giving away too much. If your free plan already includes the most useful tools with no limit, the power user has no reason to pay: you gave them the best for free. A paid plan works when crossing the boundary **is felt**: either because you hit a limit, or because paying unlocks value that didn't exist before.

That's why it's worth structuring plans by **data depth and proactivity**, not by number of tools:

- **Free**: core tools, 30-day history, reactive only (answers when you ask).
- **Pro** (~$7/month): full history, weekly *digest*, smart alerts. In other words: proactivity.
- **Coach** ($19–39/month): the digest of *several* athletes for a trainer.

Notice the logic: what separates Free from Pro isn't "more tools," but **depth** (full history) and **proactivity** (the digest you built in Chapter 5). That's value you can feel.

> **Strategic note.** The **Coach** plan is often the strongest conversion path, and not by chance: it's a business expense. A coach who charges their athletes easily justifies $29/month as a work tool; an individual consumer, by contrast, weighs every subscription. "Business expense" is a more durable motivation than "personal indulgence." That's why it pays to have your architecture (remember `forAthlete()`) ready for multi-athlete early.

Technically, a plan is just a field on the user and some checks. Laravel Cashier integrates Stripe for billing; once paid, you set `$user->plan = 'pro'` and your tools and jobs read that field to decide what to offer.

```php
public function handle(Request $request): Response|ResponseFactory
{
    if ($request->user()->plan === 'free' && $request->integer('days', 7) > 30) {
        return Response::error(
            'History beyond 30 days is a Pro feature.'
        );
    }
    // ...
}
```

That small `error` isn't a punishment: it's the upgrade trigger, placed exactly where the power user feels the limit.

## Deployment: get it off your machine

"Works on my machine" is not a product. You need it running on a server reachable over the internet, with HTTPS. You have several options, from more to less managed:

- **Managed platforms** (like Laravel Cloud or Forge + a VPS): you deploy with little effort, and they handle the server, certificates, and queues.
- **A hand-rolled VPS**: more control, more work. You install PHP, a web server, the database, and configure the certificates yourself.

Either way, there are two things you can't forget:

1. **Environment variables.** Your local `.env` doesn't travel to the repository; in production, you define those same secrets in the service's panel. The Garmin `client secret`, the LLM key, the Stripe key: they all live there, encrypted and out of the code.
2. **The scheduler and queues.** Your weekly digest only goes out if something runs Laravel's scheduler continuously. In production that's a system task (a cron calling `schedule:run` every minute) and, for heavy work, a queue *worker*.

> **Careful.** When deploying, update the OAuth *redirect URI*: locally it pointed to `localhost`, but the provider will reject that callback in production. Your app must register the real public URL. It's a bug as common as it is frustrating to diagnose.

## Security: the non-negotiable minimum

You don't need to be a security expert to avoid the big mistakes. Follow this list and you'll be ahead of most:

- **Secrets out of the code.** You know this: `.env`, never the repo.
- **Tokens encrypted at rest.** The `encrypted` cast from Chapter 4.
- **HTTPS always.** No exceptions; tokens don't travel in the clear.
- **Rate limiting on tools.** A user (or an assistant in a loop) shouldn't be able to call your tool a thousand times a minute. The `throttle` you put on the server's route in Chapter 4 does exactly that; adjust the number to your case.
- **Least privilege.** When requesting OAuth *scopes*, ask only for what you need to read. Fewer permissions, less risk, more user trust.
- **Document your security posture.** A simple page explaining what data you store, how you encrypt it, and what permissions you request. In a product that touches health data, that transparency is a differentiator, not a formality.

## Differentiate where it matters

A market reality: the "be first" window closes fast. Others will offer similar connections. Your durable differentiation won't be "I arrived first," but harder-to-copy things: **read and write** access (not just reading data, but acting), **documented security**, and the multi-athlete **Coach** plan. Build toward those strengths.

## Chapter summary

- Structure plans by **depth and proactivity**, not tool count; the upgrade trigger must be **felt**.
- The **Coach** plan (a business expense) tends to convert better than the individual consumer; keep your architecture multi-athlete ready.
- Deploy to a service with HTTPS, define **secrets** in the panel, and make sure the **scheduler and queues** actually run (or the digest won't send).
- Update the OAuth **redirect URI** when moving to production.
- Follow the minimum security list: secrets out of the code, encrypted tokens, HTTPS, rate limiting, least privilege, and a documented security posture.

In **Chapter 7** we put the product in front of real users: distribution channels, each community's norms, and why reactivating beats acquiring.
