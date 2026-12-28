{mainmatter}

# Chapter 1. What is an AI-native app

> *The assistant is the new home screen.*

## A change of front door

Think about how you use software today. You want to know how much you spent this month: you open a banking app, find the right tab, apply a date filter, interpret a chart. You want to know how you slept: you open another app, tap "sleep," scroll back to last week, compare small numbers on a small screen.

In every case there's a silent pattern: **you do the work of navigation**. The app stores the data, but you're the one who remembers where everything is, which button to press, and how to read the result. The app gives you a display case; you're the one who walks through it.

For forty years that was the only possible way. The interface —the menus, the buttons, the dashboards— *was* the product. Learning an app meant learning its map.

AI assistants break that contract. Now you can type, in your own language, *"how did I sleep this week compared to last week?"* and expect a direct answer. There are no tabs to remember and no filters to apply. The question *is* the interface.

This has a huge consequence for anyone building software: **if the user is already in the conversation, why force them to leave it?** The front door to your product stops being an icon on a phone and becomes the assistant itself. That's what I mean when I say *the assistant is the new home screen*.

## What "AI-native" means (and what it doesn't)

"AI-native" is a buzzword, and like every buzzword it gets misused. Let's pin down the meaning we'll use in this book.

It is **not** AI-native to bolt a chatbot onto an app that already exists. Dropping a chat bubble in the corner of your website to answer FAQs is useful, but it's still a traditional app with a helper glued on top. The main interface —the screen with buttons— is in charge; the chat is decoration.

It **is** AI-native when the assistant is the *primary* place where the work happens, and your application exists to give that assistant two things: **data it doesn't have** and **actions it can't take on its own**. The assistant brings the language and the reasoning; your app brings access to the real world: the user's database, a third party's API, the ability to send an email or create a record.

Put differently:

- A **traditional** app delivers an **interface** for a person to use.
- An **AI-native** app delivers **capabilities** for an assistant to use on a person's behalf.

That shift —from "interface for humans" to "capabilities for an assistant"— is the heart of this whole book. It changes how you design, how you test, and even how you charge.

## The two directions of the arrow

It's worth separating clearly the two layers I mentioned in the preface, because they're easy to confuse:

- **Building *with* AI** is about *how you work*. You use an assistant to write code faster, understand an error, or design a database schema. The AI is on your side of the keyboard.
- **Building *for* AI** is about *what you build*. The final product is meant to be consumed by an assistant. The AI is on the user's side.

You can do one without the other. You can build a traditional app using AI as a copilot (only the first layer). And you could, in theory, build an AI-native app writing every line by hand with no help (only the second). But the combination is the interesting part, and it's what you'll do in this book: **you'll use AI to build a product that, in turn, AI will use.**

## MCP in plain language

If the assistant is the front door, we need a standard way for that assistant to discover your app and use it. That mechanism is called **MCP**, for *Model Context Protocol*.

The best analogy is **USB-C**. Before a universal connector, every device came with its own cable and its own plug; connecting two things from different makers was a gamble. USB-C got everyone to agree: one connector, and any device that respects it understands any other.

MCP does the same thing, but for connecting AI assistants to applications. It's an open standard that defines how an assistant:

1. **Discovers** what your app can do (its available "tools").
2. **Calls** one of those tools with the data it needs.
3. **Receives** the result in a format it can understand and explain to the user.

Here's the important part: **if your app speaks MCP, you don't have to integrate separately with Claude, with ChatGPT, and with Gemini.** You speak the protocol once and any compatible assistant can use your product. Write once, connect to many.

In this book you'll build an **MCP server**: an application that exposes a set of tools through this protocol. Don't worry if it still sounds abstract —in Part 2 we'll write the first one, line by line, and it will all click.

## The anatomy of what you'll build

Before writing a single line, it helps to have the full map in your head. This is the general shape of almost any AI-native app, and the one ours will have:

![Anatomy of an AI-native app: the assistant is the front door; your MCP server lives behind it and connects to the data, an LLM, and a database.](architecture-overview.png)

Read it left to right:

- **You (the user)** don't open an app: you talk to an **AI assistant**.
- The **assistant** understands the request and, through **MCP**, discovers and calls the tools your app exposes. This is the connection highlighted in green: the bridge we'll build.
- **Your app** (the **MCP server**, written in Laravel) is the brain. When it receives a call, it does the real work and returns an answer.
- To do that work, your app leans on three things behind the scenes:
  - an **external API**, where the user's data comes from;
  - an **LLM API**, which you'll use for AI tasks such as drafting natural-language summaries;
  - a **database**, where you store users, access tokens, and other information.

Notice one key detail: there are **two** places where AI shows up in this drawing. One is the user's assistant (on the left), which you do **not** control. The other is the LLM API your app calls on its own (bottom center), which you do control and program. Confusing the two is a common mistake; throughout the book we'll keep them clearly apart.

## What you need before you start

In the next chapter we'll set up the environment carefully, but so there are no surprises, here's what we'll use:

- A computer running **macOS, Linux, or Windows** (with WSL on Windows; I'll explain that when we get there).
- **PHP** and **Composer** (PHP's package manager), for Laravel.
- **Node.js**, for some development tooling.
- A code editor; I recommend **Visual Studio Code**, which is free.
- An account with an **AI assistant** that supports MCP, to test your app from the user's side.
- An **API key from an LLM provider** for your server's AI tasks (you'll create the account later, when we need it).

You don't need any of this ready right now. I just wanted you to see the whole landscape before taking the first step.

## Chapter summary

- Traditional software gives you an **interface** you navigate; an **AI-native** app gives **capabilities** an assistant uses on your behalf.
- The AI assistant becomes the **front door** —the new home screen— and your app lives behind it.
- Building today has **two layers**: building *with* AI (how you work) and building *for* AI (what you build). This book covers both.
- **MCP** is the standard —the "USB-C" of AI apps— that lets any assistant discover and use your product. Write once, connect to many.
- Every AI-native app shares the same anatomy: user → assistant → (MCP) → your server → data, LLM, and database.

In **Chapter 2** we leave the theory behind and set up the development environment from scratch, to create the project we'll work on for the rest of the book.
