# Chapter 12. Agendugo: reuse without copying

Agendugo is a booking and scheduling SaaS for service businesses. When it started there were already two bases to build on: a booking app made for a single business, and Timbra. The question was which one to copy.

## The closest-looking base isn't always the best

The booking app looked like the obvious choice, because it already had appointments and schedules. But it was designed for one business and one calendar. Adding "company" to every table, query, and permission would have meant rewriting it.

Timbra had no calendar, but it did have what is hard to add later: separation between companies, access control, and project structure. The decision was to use Timbra as the skeleton and the booking app as a reference for the domain.

**The rule:** start from the base that already solves what is hardest to change, not the one with the most similar screens.

With AI this matters even more. Generating screens is cheap; fixing a bad foundation is still expensive.

## Two people, the same slot

Two customers book 10:00 at the same time. Both see it free and both confirm. If the code only checks and then saves, you'll have two appointments in the same slot.

It's a classic bug in generated code, because the naive version passes every test that runs one at a time. Agendugo's solution:

1. Open a transaction.
2. Lock the professional's row.
3. Check again that the slot is still free.
4. Save the appointment and release the lock.

The second booking waits, checks again, and gets a "no longer available."

Asking to "avoid double bookings" isn't enough. Ask **what happens if two requests arrive at the same time**, and ask for a test that proves it.

## Two products talking to each other

When an appointment is fully paid, Agendugo can send the sale to Timbra to be invoiced. They don't share a database, only an API:

- Each sale carries an external reference that identifies it.
- If customer details are missing, the sale can be put on hold instead of getting lost.
- Agendugo checks the result; it doesn't take it for granted.

That way each product can change on the inside without breaking the other. And an agent can work on one without having to understand both.

## Decide in writing

The product starts with one industry, but it must serve others. That decision lives in a short document: context, decision, and consequences. It says what gets done now and what is left for a second phase.

For a person it's memory. For an agent it's more than that: without the document, every new conversation may propose again what you already ruled out.

## What to take away

- Choose your base by what is expensive to change.
- Always ask about concurrency.
- Integrate through an API, with your own references and states you can query.
- Write down the decisions you rejected too.

**Exercise.** Find a "check, then save" in your project. Write a test with two simultaneous requests and see what happens.
