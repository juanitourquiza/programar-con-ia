# Chapter 13. Hackeruna: several agents in one repo

Hackeruna is a news and projects site: Angular in front and WordPress behind. More than one agent works in that repo. As on any team, the problem stops being writing code and becomes staying out of each other's way.

## A file for the handoff

A new agent doesn't remember what the previous one did. `HANDOFF.md` fills that gap: it explains what the repo is, how work is done in it, and what a newcomer must know.

A good handoff answers four questions:

1. What is this, and where is each part?
2. Who can do what?
3. What must not be touched without permission?
4. What was left half done?

It should be short. If it grows too much, move the documentation elsewhere and leave only the links here.

## House rules

- **One default agent for code.** The others step in when asked.
- **One branch per agent**, with its name in front: `claude/...` or `hermes/...`.
- **A working copy for each one**, using `git worktree`, so they don't share half-edited files.
- **Nothing goes straight to `main`.** Everything ends in a pull request.
- **A person decides when to deploy.**

Creating a working copy takes a single command:

```bash
git worktree add ../my-project-claude -b claude/better-search
```

## The AI that reviews needs protection too

Every pull request can get an automatic review from a model. That adds a risk: the reviewer reads text someone else wrote, and that text may try to give it orders.

So it pays to:

- Give the reviewer only the permissions it needs.
- Never run it with secrets on code coming from a fork.
- Treat the contents of the pull request as data, never as instructions.
- Leave the final decision to a person.

## This book works the same way

The book you're reading lives in an open repo, with history, reviewable changes, and a list of what's pending. Chapters 9 to 13 were prepared with an agent, from each project's documentation and code. What gets told and when it's published is a person's decision.

If you find a mistake, open an issue. It's the same method, applied to text.

## What to take away

- Write the handoff before you need it.
- Isolate each agent with its own branch and working copy.
- An automatic reviewer is one more input to protect.
- People decide what gets merged and what gets published.

**Exercise.** Write your project's `HANDOFF.md` in under a page. Give it to an agent in a new conversation and ask it to explain the repo to you. Whatever it gets wrong is what's missing.

## Where to go next

You've reached the end. You started with a tool that returned made-up data and you finish with a method for several agents to work on a real product without getting in each other's way. The libraries in this book will change; the questions will still serve you: what can go wrong, how do I check it, and who decides. Go and build.
