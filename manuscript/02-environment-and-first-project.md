# Chapter 2. Set up your workshop: environment and first project

In the previous chapter we saw *what* we're going to build and *why*. This chapter is different: here we get our hands dirty for the first time. Before a carpenter cuts a single board, they set up their workshop: sharpen the tools, clear the bench, keep everything within reach. We'll do the same. By the end of this chapter you'll have a live Laravel project running on your machine, ready to become your AI-native app.

Don't skip steps even if you already have something installed. Verifying that each piece is at the right version now saves you hours of confusion later.

## The pieces we'll install (and why)

Four things, and one that almost installs itself:

- **PHP**, the language Laravel runs on. We need version **8.3 or higher**.
- **Composer**, PHP's package manager. It's what downloads Laravel and all its dependencies, just like `npm` does in the JavaScript world.
- **Node.js**, which doesn't run our app but does run some front-end development tooling.
- **A code editor**. We'll use **Visual Studio Code**, free and with excellent AI support.
- **The Laravel installer**, a small utility that creates new projects with a single command. It gets installed alongside PHP if you use the methods below.

> **Note.** Laravel moves fast. As I write this, the current version is **Laravel 13**, released in March 2026, which also has an official *AI SDK* (the `laravel/ai` package) for talking to language models. We'll use that capability in Part 4. If there's a newer version by the time you read this, the steps are almost identical; the philosophy doesn't change.

## The short path: install PHP and Laravel in one go

For years, installing PHP was the most frustrating part of getting started with Laravel. Today there are shortcuts that install PHP, Composer, and the Laravel installer in one shot. Pick the one for your system.

### macOS

The most convenient option is **Laravel Herd**: an application that installs PHP, keeps a web server running in the background, and includes the `laravel` command. Download it from the Herd website, open it once, and you're set.

If you prefer the terminal, `php.new` does the job:

```bash
$ /bin/bash -c "$(curl -fsSL https://php.new/install/mac/8.5)"
```

### Windows

Open **PowerShell as Administrator** and run the `php.new` installer (this installs PHP, Composer, and the Laravel installer):

```powershell
# Run as Administrator
Set-ExecutionPolicy Bypass -Scope Process -Force; `
[System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; `
iex ((New-Object System.Net.WebClient).DownloadString('https://php.new/install/windows/8.5'))
```

> **Note.** On Windows you can also work inside **WSL** (the Linux subsystem for Windows), which many developers prefer because the environment resembles production. If you already use WSL, follow the Linux instructions inside your distribution.

### Linux

```bash
$ /bin/bash -c "$(curl -fsSL https://php.new/install/linux/8.5)"
```

### Verify everything landed

Close and reopen your terminal (so it recognizes the new commands) and check the versions:

```bash
$ php --version
$ composer --version
$ laravel --version
```

Each command should respond with a version number. If one says "command not found," check that the installation finished without errors and that you restarted the terminal.

> **Careful.** If `php --version` shows a version lower than 8.3, you have an old PHP installed that's "winning" in the system's search order. The installers above usually fix this; if not, it's the perfect moment to ask AI for help (see the box at the end of the chapter).

## Install Node.js

We'll use Node sparingly, but it's good to have. Download it from its official site (choose the **LTS** version, the long-term support one) or, if you like the terminal, use a version manager like `nvm`. Verify:

```bash
$ node --version
$ npm --version
```

## The editor: Visual Studio Code

Download **VS Code** from its official site and install it. Open it and, in the extensions tab (the squares icon in the sidebar), install at least:

- **PHP Intelephense** — autocompletion and error detection for PHP.
- **Laravel Extension Pack** — Laravel-specific shortcuts and helpers.

> **With AI.** VS Code is also where your copilot will live. You can use an AI assistant extension inside the editor, or a command-line tool like Claude Code, to request changes, explanations, and fixes without leaving the project. Throughout the book I'll show you *how* to ask well; for now, it's enough to know that helper will be one keyboard shortcut away.

## Create the project

Here we go. Move to the folder where you keep your projects and create a new one. We'll call our example app **FitPulse**: an app that connects physical activity data to an AI assistant. The name is just a didactic placeholder; feel free to change it to whatever you like.

```bash
$ cd ~/Projects          # or wherever you prefer
$ laravel new fitpulse
```

The installer will ask you a few questions (starter kit, testing framework, database). To follow the book, choose the **minimal / default** options: no starter kit, and **SQLite** as the database (the simplest to start with, requiring nothing extra to install). We can always change this later.

When it's done, enter the folder:

```bash
$ cd fitpulse
```

### A look at what got created

Laravel generates many folders, but you don't need to understand them all today. These are the ones that matter for this book:

![The structure of a Laravel project, with the key folders highlighted.](project-structure.png)

The essentials in one sentence: your **code** lives in `app/`, your **routes** in `routes/`, your **configuration** in `config/`, your **database** is defined in `database/`, and your **secrets** (API keys, passwords) go in the `.env` file, which should **never** be pushed to a public repository.

## Start the server

A single command spins up a development web server:

```bash
$ php artisan serve
```

You'll see a message telling you the server is running at `http://localhost:8000`. Open that address in your browser and you should see Laravel's welcome page. If you see it, **congratulations: you have a web application running on your machine.** To stop the server, go back to the terminal and press `Ctrl + C`.

> **Note.** `artisan` is Laravel's command-line tool; we'll use it constantly. If you type `php artisan list` you'll see everything it can do. Don't be overwhelmed: we'll learn its commands one at a time, as we need them.

## Put the project under version control

Even working alone, Git is your safety net: it lets you roll back when something breaks. Laravel usually initializes Git automatically when creating the project; if not, do it yourself:

```bash
$ git init
$ git add .
$ git commit -m "Initial FitPulse project"
```

Notice that the `.gitignore` file Laravel includes already excludes `.env` and other things that shouldn't travel to the repository. That detail —keeping secrets out of version control— is your first security best practice, and we'll return to it in Part 3, when we store real access tokens.

## A first "with AI" gesture

Now that you have the project, try something: open the folder in VS Code and ask your AI assistant to give you a tour.

> **With AI.** A good first *prompt* is specific and scoped. Instead of *"explain Laravel to me,"* try: *"I'm new to Laravel. Look at the `routes/web.php` file in this project and explain it to me, line by line, as if I'd never seen the framework."* The difference between a useful answer and a generic one almost always comes down to how much context and specificity you give the request. We'll practice this in every chapter.

Later we'll also meet tools designed to help AI understand your Laravel project deeply, like Laravel 13's own *AI SDK* (so **your app** can call models) and utilities that connect AI agents to the framework (to build *with* AI). Again, the two directions of the arrow.

## Chapter summary

- You set up your "workshop": **PHP 8.3+**, **Composer**, **Node.js**, and **VS Code**, using the modern installers (`php.new` or Herd) that get everything ready in one shot.
- You created your first project with `laravel new fitpulse` and started it with `php artisan serve`, seeing the welcome page at `http://localhost:8000`.
- You met the folders that matter: `app/`, `routes/`, `config/`, `database/`, and the secrets file `.env`.
- You put the project under Git and saw your first security rule: secrets never go to the repository.
- You took your first "with AI" step: asking the assistant for a project tour with a specific *prompt*.

In **Chapter 3** we reach the heart of the book: we'll write our first **MCP server** and expose the first **tool** for an AI assistant to call. There you'll finally see the magic of an app that AI uses on your behalf.
