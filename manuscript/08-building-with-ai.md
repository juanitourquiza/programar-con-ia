# Chapter 8. Building with AI: the method behind the method

Your app is built, and it's time to close the loop of the title. Everything so far was about building *for* AI: an app an assistant uses. This chapter is about the other half: building *with* AI. Because the truth behind everything you did is that you can do it much faster —and learn much more— if you use an AI assistant as a copilot, with method. Even this book was written that way.

## AI doesn't replace your judgment; it amplifies it

Let's start with the important part, so nothing that follows is misread: AI is an extraordinary accelerator and a fallible collaborator. It writes code that's sometimes wrong, invents details with complete confidence, and doesn't know what you didn't tell it. Your job doesn't disappear: it changes. You move from *writing every line* to *directing, reviewing, and deciding*. The judgment is still yours. Someone who delegates without reviewing isn't programming with AI; they're gambling.

## Where AI shines in a project like this

Throughout the book you saw "With AI" boxes. Gathered together, they sketch a method. AI performs especially well at:

- **Understanding unfamiliar or new code.** "Explain this file line by line as if I were new to the framework." Ideal when landing in Laravel or `laravel/mcp`.
- **Writing scoped code.** "Add validation to this method," "write a migration for this table." Small, verifiable tasks.
- **Designing schemas and structures.** "Given that I store tokens with expiry and refresh, what columns and indexes would this table have?"
- **Writing and critiquing prompts.** As you saw in Chapter 5, AI improves your own prompts.
- **Drafting product copy.** MCP tool descriptions, onboarding emails, your Product Hunt first comment.
- **Writing tests.** "Generate tests for this token refresh service, including the case where the refresh fails."

## The method in four habits

Programming with AI seriously comes down to four habits:

1. **Give context and be specific.** The difference between a generic answer and a useful one is almost always the context. "Fix it" is a bad request; "in this method, `days` can arrive negative and breaks the query; validate it's between 1 and 90 and return a clear error" is a good one.
2. **Ask in small pieces.** One-method changes, not whole-app rewrites. Small pieces get reviewed; large ones get accepted blindly.
3. **Always review.** Read every line you accept. If you don't understand it, ask for an explanation before using it. Never paste code you don't understand into something that touches user data.
4. **Close the loop with tests.** A change with a passing test is a change you can trust. AI helps you write both halves.

> **With AI.** There's a category of tools that take this further: agents that work inside your project (from the command line or the editor) and first-party utilities like **Laravel Boost**, an MCP server that gives the assistant deep knowledge of *your* Laravel app: your models, your routes, your config. It is, once again, MCP —but now in service of the builder, not the end user. Once more, the two directions of the arrow.

## How this book was written

It's no secret: this book leaned on AI at every stage, with the same method you just read. It was used to structure the outline, to draft and polish drafts, to generate the diagrams, to verify current versions and commands against the documentation, and to translate between the two editions. But every decision —what to teach, in what order, which example, what to leave out— was human. AI was the tireless copilot; the direction came from a person. That split —the machine accelerates, you decide— is exactly the one I recommend for your own product.

The second edition left a lesson of its own. While revising it, code from the first one turned up that read very well and didn't work: it used classes and methods the libraries don't have. It was fixed by checking the official documentation and running the main pieces in a fresh project. It's the third habit seen from the other side: an example that looks right is not an example that has been checked.

## The full circle

Think about what you achieved. You started not knowing what MCP was. You set up an environment, created a project, wrote an MCP server with tools, connected real data with OAuth, called an LLM, built a proactive digest, turned it into a product with plans and security, and learned to launch it. And you did it programming **with** AI to build something **for** AI.

That double competence —using AI as a tool and building products AI uses— is, right now, one of the most valuable you can have. The assistant became the new home screen; you now know how to build what lives behind it.

## Chapter summary

- AI **amplifies** your judgment, it doesn't replace it: you move from writing every line to directing, reviewing, and deciding.
- It shines at understanding code, writing scoped changes, designing structures, improving prompts, drafting copy, and writing tests.
- Four habits: **context and specificity**, **small pieces**, **always review**, **close with tests**.
- Tools like **Laravel Boost** bring MCP to the builder's side.
- This book was written with that same method: the machine accelerates, the person decides.

You now have both halves of the craft. In **Part 8** you'll see them at work in five real projects. **Chapter 9** starts with the method: what happens when these four habits stop depending on your memory and become a tool.
