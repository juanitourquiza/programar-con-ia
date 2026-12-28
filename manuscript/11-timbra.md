# Chapter 11. Timbra: AI where mistakes are expensive

Timbra is a multi-company e-invoicing SaaS that starts with Ecuador. An invoice isn't just another screen: it has tax consequences. It's a good place to learn which decisions you don't delegate to an agent.

## Audit before you reuse

There were two old invoicing repositories. The temptation was to ask AI to modernize them. The first step was to ask for an audit, touching nothing.

The result changed the plan: the tax logic sat inside very large controllers, and the only tests were the framework's examples. The decision was to start over and bring in only what survived a review, tests, and a check against current regulations.

The audit also wrote down what it had **not** checked. Always ask for that: a report that doesn't state its limits looks safer than it is.

## States tell the truth

Invoicing has words that look alike and don't mean the same thing:

| State | What it means |
|---|---|
| Received | The request arrived |
| Approved | A person reviewed it |
| Paid | The money was recorded |
| Authorized | The tax authority accepted it |

If the code or the agent mixes them up, someone will believe they have a valid invoice when they don't. That's why the rule is written in the project's instructions: an approved request is never described as an issued invoice.

## Retry without duplicating

An app sends a sale and the network drops. Did it arrive? Sending it again could duplicate it. The solution is an idempotency key, an identifier that travels with the operation:

```http
POST /api/v1/integration/invoice-requests
Idempotency-Key: appointment-184-completed
```

- Same key and same content: it returns the request that already exists.
- Same key and different content: it rejects it with a `409`.

The second rule is easy to forget, and it's the one that uncovers bugs in the caller.

## Permissions are never assumed

Timbra's instructions say what an agent may not do on its own: issue real invoices, process payments, or deploy to production. Each one needs explicit, one-time permission.

Those rules don't live only in a document. Sending to the tax authority's test environment is off by default and has to be switched on deliberately. **An instruction guides the agent; a control in the code stops it.**

## What to take away

- Ask for an audit first, and require it to state its limits.
- Name states after what actually happened.
- Every operation involving money needs idempotency.
- Block the irreversible in the code, not just in the instructions.

**Exercise.** List the irreversible actions in your project. Next to each one, note what stops it today: an instruction or a control?
