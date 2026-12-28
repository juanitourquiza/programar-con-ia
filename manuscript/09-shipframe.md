# Chapter 9. ShipFrame: the method turned into a tool

An AI agent writes code very fast. That doesn't mean it delivers well. It may start editing before it understands the task, say the tests pass without having run them, or approve its own work.

You can fix that with good instructions, but you'd have to repeat them in every project and every conversation. That's where ShipFrame comes from: it's the way of working written down as files the agent reads and follows. It's open source, MIT-licensed, and works with Claude Code, Codex, OpenCode, and other agents that read `AGENTS.md`.

## The path of a task

This is the full cycle, as its website explains it:

![The eight steps of ShipFrame, from context to pull request. Screenshot of shipframe.hackeruna.com.](shipframe-steps.png)

They don't all carry the same weight. These are the ones that prevent the most failures:

| Step | What it prevents |
|---|---|
| Context | The agent inventing the architecture instead of reading it |
| Plan | Solving a different problem from the one you asked about |
| Test first | Writing tests tailored to its own mistake |
| Review | The one who writes the code also approving it |
| Evidence | "Done" meaning "I think it works" |

## Who does what

Behind those steps there isn't a single agent doing everything. There are several, each with its own job:

![How the work is split: entry, orchestration, build, review, and delivery. Screenshot of shipframe.hackeruna.com.](shipframe-flow.png)

Read it from top to bottom:

1. **Entry.** A *hook*, a small program that runs with every message, separates questions from real work. A question gets a direct answer.
2. **Orchestration.** One agent reads the project's rules and decides which specialist should take over. If it tries to edit files itself, you're asked to approve.
3. **Build.** First the plan, then the failing tests, and finally the change that makes them pass.
4. **Review.** Another agent approves or blocks. If it blocks, the work goes back: that's the red arrow in the diagram.
5. **Delivery.** A draft pull request with the real output of the commands.

The idea is useful even if you never install ShipFrame: **split the roles and put a check at every step where a mistake is expensive.**

## Try it

Inside one of your projects:

```bash
npx shipframe install --claude
npx shipframe init --dry-run
```

The first command installs it for Claude Code. The second shows the profile it would create for your project, without writing it. If you like it, run it again without `--dry-run`.

Then ask for things normally:

```text
Plan issue 42 and split it into subtasks.
Implement the login attempt limit according to the plan, tests first.
Review my changes before I open the PR.
```

If you don't have a project at hand, `shipframe-demo` is a small repo with real issues to practice on.

## One bug, step by step

Suppose a form accepts dates in the past. Without a method, you ask "fix it" and get a change that looks right. With one:

1. The agent reproduces the bug and writes a failing test.
2. It makes the smallest change that gets the test to pass.
3. It runs the rest of the tests.
4. Another agent, one that didn't write the code, reviews the change.
5. The PR includes the real output of the commands.

The difference is in what you receive: the code, plus the proof that it works.

## When not to use it

A question doesn't need a plan, and a wording change doesn't need five agents. Every step costs time and tokens. Use the full path when a mistake would be expensive, and part of it when it wouldn't.

## What to take away

- If you repeat an instruction in every conversation, write it in a file in the repo.
- Ask for evidence, not claims.
- Keep the writer and the reviewer separate, even when both are agents.

**Exercise.** Take the last bug you fixed with AI. Was there a test that failed before the change? If not, write it now and check that it fails without your fix.
