# Chapter 3. Your first MCP server and your first tool

This is the chapter the book is named after. Until now we prepared the ground; here we build the piece that turns your project into an *AI-native* app: an **MCP server** with a **tool** an AI assistant can discover and call. When you finish, you'll be able to open Claude (or any MCP client) and ask it something that *your* code answers.

## The idea in one sentence

Remember Chapter 1: a traditional app offers an interface for a person; an AI-native app offers **capabilities** for an assistant. In MCP, each capability is called a **tool**. A tool is, in essence, three things:

- A **name** and a natural-language **description** (so the assistant knows when to use it).
- An **input schema**: what arguments it needs and of what type.
- A **handler**: the code that runs and returns a result.

The assistant reads the description, decides whether the tool fits what the user asked, calls it with the right arguments, and explains the result. That cycle is the heartbeat of every AI-native app:

![The lifecycle of an MCP call, from discovering the tool to explaining the result.](mcp-lifecycle.png)

## Install the official package

Laravel has a first-party package for this: **`laravel/mcp`**. Inside your `fitpulse` project:

```bash
$ composer require laravel/mcp
$ php artisan vendor:publish --tag=ai-routes
```

The first command adds MCP support. The second creates a dedicated routes file, `routes/ai.php`, where you'll register your servers. The idea is the same as `routes/web.php`, but instead of web pages, you expose tools for assistants.

> **Note.** `laravel/mcp` moves fast (the examples in this edition were tested with version 1.4). Exact class or command names may vary between versions; the official documentation, at `laravel.com/docs/mcp`, is your source of truth. What does **not** change is the concept: server, tool, schema, handler. Learn the concept and you'll always figure out the syntax.

## Create your first tool

We'll expose something simple but real: a tool that returns a summary of the user's latest workout. Scaffold it with Artisan:

```bash
$ php artisan make:mcp-tool LatestActivity
```

This creates a class in `app/Mcp/Tools/LatestActivity.php`. Open it and make it look like this; you'll recognize the three parts:

```php
<?php

namespace App\Mcp\Tools;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\ResponseFactory;
use Laravel\Mcp\Server\Attributes\Description;
use Laravel\Mcp\Server\Tool;

// 1) The description: the assistant reads it to decide when to use it.
#[Description('Returns the most recent workout of the user: type, duration, distance, and average heart rate.')]
class LatestActivity extends Tool
{
    // 2) The input schema: which arguments it accepts (none required).
    public function schema(JsonSchema $schema): array
    {
        return [
            'days' => $schema->integer()
                ->description('How many days back to look.')
                ->default(7),
        ];
    }

    // 3) The handler: the code that runs and returns the result.
    public function handle(Request $request): Response|ResponseFactory
    {
        // The assistant can send anything: always validate.
        $request->validate(['days' => 'integer|min:1|max:90']);

        // Sample data. In Chapter 4 it will come from the real API
        // and we'll use "days" to narrow the search.
        $activity = [
            'type' => 'Run',
            'duration_min' => 42,
            'distance_km' => 7.3,
            'avg_hr' => 154,
        ];

        return Response::make(Response::text(
            "Your most recent activity was: {$activity['type']}, "
            . "{$activity['distance_km']} km in {$activity['duration_min']} min, "
            . "averaging {$activity['avg_hr']} bpm."
        ))->withStructuredContent($activity);
    }
}
```

The response carries two things: a **text** any assistant understands, and the same **structured data**, in case the client wants to use it.

Notice the discipline: the **description** is written *for the assistant*, not for a human reading documentation. It's a part of the code where writing well in English (or Spanish) matters as much as writing good PHP. If the description is vague, the assistant won't know when to call it.

## Register the server

A tool is offered through a server. Create one with Artisan:

```bash
$ php artisan make:mcp-server FitPulseServer
```

In `app/Mcp/Servers/FitPulseServer.php`, add your tool to the list:

```php
<?php

namespace App\Mcp\Servers;

use App\Mcp\Tools\LatestActivity;
use Laravel\Mcp\Server;
use Laravel\Mcp\Server\Attributes\Instructions;
use Laravel\Mcp\Server\Attributes\Name;
use Laravel\Mcp\Server\Attributes\Version;

#[Name('FitPulse')]
#[Version('1.0.0')]
#[Instructions('Reads the physical activity data of the user.')]
class FitPulseServer extends Server
{
    protected array $tools = [
        LatestActivity::class,
    ];
}
```

And give it an address in `routes/ai.php`:

```php
<?php

use App\Mcp\Servers\FitPulseServer;
use Laravel\Mcp\Facades\Mcp;

Mcp::web('/mcp/fitpulse', FitPulseServer::class);
```

That's it: a server offering one tool at the `/mcp/fitpulse` path of your app.

> **Careful.** If the assistant doesn't "see" a new tool, first check that it's in the `$tools` list. If you had cached your routes, run `php artisan route:clear`. And if nothing changes, reconnect the server in your client: many read the tool list only when they connect.

## Test it from an assistant

Before using an assistant, check the tool on its own. With the dev server running (`php artisan serve`), open another terminal and launch the inspector:

```bash
$ php artisan mcp:inspector mcp/fitpulse
```

If it works there, connect your MCP client. In all of them you provide a name and your server's address. With Claude Code, for example:

```bash
$ claude mcp add --transport http fitpulse http://localhost:8000/mcp/fitpulse
```

> **Note.** `localhost` exists only on your machine. An assistant running in the cloud, such as the web or mobile ones, can't reach it: for those you'll need a public address with HTTPS, which we'll cover in Chapter 6.

Once connected, try typing something natural to the assistant:

> *"How was my last workout?"*

If all is well, the assistant will **discover** your `LatestActivity` tool, **call** it, receive the summary, and **explain** it in its own words. You've just closed, for the first time, the full cycle of an AI-native app: the user spoke, the assistant used *your* code, and nobody opened a dashboard.

> **With AI.** This is a perfect moment to lean on your copilot. A good *prompt*: *"I have this MCP tool class in Laravel. Add a clear, friendly error message for when `days` isn't between 1 and 90. Show me only the modified `handle` method."* Asking for small, scoped changes —and reviewing them— is far more productive than asking it to "build the whole app."

## A design note: small, honest tools

The beginner's temptation is to create one giant tool that "does everything." Resist. Assistants choose better among several small, well-described tools than facing a single huge, ambiguous one. A good tool does **one thing**, describes it clearly, and returns structured data. In the next chapters we'll add several (sleep, HRV, trends), each focused.

## Chapter summary

- An **MCP tool** is three things: name/description, input schema, and handler.
- You installed the official `laravel/mcp` package, created your first tool with `make:mcp-tool`, added it to a server, and gave it an address in `routes/ai.php`.
- You learned that the **description** is written *for the assistant*: it's as important as the code.
- You closed the **MCP lifecycle** for the first time: discover, call, execute, respond, explain.
- You checked the tool with the **inspector** before connecting an assistant.
- Design rule: many small, honest tools beat one giant tool.

In **Chapter 4** we replace the sample data with real data: we'll connect an external API via **OAuth** and learn to store and refresh tokens safely.
