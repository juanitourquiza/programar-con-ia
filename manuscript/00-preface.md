# Preface

## Who this book is for

This is a book for someone who has already written a line or two of code —a Python script, some JavaScript in the browser, a couple of SQL queries— and wants to make a leap that until recently sounded like science fiction: **building an application that artificial intelligence uses on your behalf**.

You don't need to be an expert. I don't assume you know Laravel, or advanced PHP, or what OAuth is, and certainly not what MCP is. You'll learn all of that here, step by step, without skipping anything. But I do assume three things about you:

1. You're not afraid to open a terminal and type commands.
2. You understand what a variable, a function, and a loop are, even if in another language.
3. You have the patience to follow instructions, make mistakes, read an error, and try again.

If that describes you, you're in the right place. If you have never programmed anything at all, this book will be hard going; I'd suggest an introductory course in any language first, then come back.

## The two layers of this book

The title isn't a throwaway play on words. This book is about **two things at once**, and that double perspective is exactly what makes building software today different:

- **Building *with* AI.** You'll use an AI assistant as a copilot to write code, understand errors, design your database, and even draft your launch copy. Not as a gimmick, but as a serious, disciplined way of working.
- **Building *for* AI.** You'll build an application meant to be used *by* an AI assistant: a product that doesn't live on a screen full of buttons, but *inside* the conversation with Claude, ChatGPT, or Gemini.

Most tutorials cover, at best, the first layer. This book takes you through both, until you have something real, deployed, and —if you want— something people pay for.

## What you'll build

Over the course of the book you'll build, from scratch, a complete **AI-native** application: a server that connects real data (we'll use physical activity and wellness data as our example, because it's rich and visual) to any AI assistant through an open standard called **MCP** (Model Context Protocol).

By the end, a user will be able to open their favorite AI assistant and, with no dashboards and no technical setup, ask something like *"how did I sleep this week compared to last week?"* and get an answer built by **your** application. And not only that: your app will be able to reach out on its own and send proactive summaries.

To get there, along the way you'll learn to:

- Set up a professional development environment and create a project with **Laravel**.
- Understand what MCP is and expose your first *tool* to an assistant.
- Connect a third-party API using **OAuth**, and store and refresh tokens safely.
- Call an **LLM** (a language model) from your own code and write good *prompts*.
- Turn the prototype into a **product**: paid plans, deployment, security, and limits.
- Launch it to the world and use AI to accelerate every part of the process.

## How it's organized

The book moves the way a real project moves, not like a list of loose topics:

- **Part 0 — Mindset.** What an AI-native app is and why it changes the rules.
- **Part 1 — Foundations.** Environment, first project, version control.
- **Part 2 — The core: MCP.** Your first server and your first tool.
- **Part 3 — Real data.** OAuth and connecting to an external API.
- **Part 4 — Real AI.** Calling an LLM and building a proactive summary.
- **Part 5 — From prototype to product.** Monetization, deployment, security.
- **Part 6 — Launch.** How to put your app in front of real users.
- **Part 7 — Building with AI.** The meta-chapter: how AI accelerated everything above.
- **Part 8 — Real cases.** ShipFrame, Pulsai, Timbra, Agendugo, and Hackeruna: what changes when the product leaves the tutorial.

Each chapter ends where the next one begins. If you follow the order, you'll finish with **one single application**, not ten disconnected examples. Part 8 is different: its cases are independent and you can read them in any order.

## What's new in the second edition

- **Five new chapters**, 9 to 13, about projects where I applied this method.
- **Corrected code.** The MCP and *AI SDK* examples in Chapters 3 to 6 now use the libraries' current form. The main pieces were tested with Laravel 13.49, `laravel/mcp` 1.4, and `laravel/ai` 1.7, simulating the data provider and the model.
- **A missing step:** how your MCP server knows which user is asking.
- **An open book.** The text lives in a [public GitHub repository](https://github.com/juanitourquiza/programar-con-ia/tree/en), where you can report a mistake or propose an improvement.

## Conventions

Throughout the book you'll see a few recurring elements.

**Code blocks** appear like this, with the language indicated:

```php
// A comment explains what this line does
$greeting = "Hello, AI-native world";
echo $greeting;
```

Terminal commands start with `$` to show they go in your console (don't copy the `$`):

```bash
$ php artisan serve
```

And now and then you'll find boxes like these:

> **Note.** A useful clarification that doesn't interrupt the main thread.

> **Careful.** A common mistake or a security risk worth avoiding.

> **With AI.** A moment where I show you exactly how to ask the assistant for help with this task.

## A promise and a warning

The **promise**: if you do every exercise with your own hands —not just reading— you'll come away with a working app and your own judgment for building others.

The **warning**: the technology around AI moves fast. A command or a library version may change between the time I write this and the time you read it. That's why the book emphasizes the *principles that don't expire* (how to think about the problem) over exact syntax, and teaches you to use AI itself to resolve the mismatches when they appear.

Let's begin.
