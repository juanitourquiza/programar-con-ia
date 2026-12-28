# Chapter 10. Pulsai: an MCP server in production

Pulsai connects Garmin training data to Claude, ChatGPT, and Gemini through an MCP server. Much of this book comes from that project. What matters here is what shows up after the prototype: many users, costs, failures, and a model that is sometimes wrong.

## Start from something that already works

Pulsai didn't write its connector from scratch. It builds on `garmin_mcp`, an open project designed for one person on their own machine. The work was turning it into a service for many: identifying each user, separating their data, applying their plan, and limiting usage.

Pulsai's own code lives in a separate folder, not mixed with the original. That makes it possible to keep bringing in improvements from the source project.

**The lesson:** when you adapt an open project, put your part next to it, not on top of it.

## AI inside the product

Besides the MCP server, Pulsai has a Coach: a chat that answers using the same tools. Putting it in front of real users called for rules a prototype doesn't have.

### A budget per message

A model with tools can chain calls endlessly. The Coach has a maximum per message, five at the time of writing, and a time limit too.

What matters is what happens when the limit is reached. The system asks for one last answer **without tools**, in which the model must use only what it has already checked and say what is missing. The user gets a partial, honest answer instead of an error.

### Validate before executing

The model proposes the arguments and the server validates them against the tool's schema. If they're wrong, it returns an explanation so the model can correct them, and nothing is executed.

### "I don't know" is also a result

If a write is cut off by a timeout, it may or may not have completed. Repeating it could duplicate it, and announcing success could be a lie. In that case the Coach neither claims it worked nor retries on its own: it asks the user to check.

### The model has no clock

Ask it what you trained "today" and it will have to guess the date. That's why every request includes the day and date in the user's time zone. It looks like a detail, until someone asks at night from Quito and the server is already in tomorrow.

## Charging without surprises

Every question to a model has a cost, so the free and paid plans have different quotas. Two rules are worth copying:

- Reserve the quota at the start and give it back if the answer fails.
- Keep an off switch on the server, one that doesn't depend on releasing a new version.

## What to take away

- An MCP tool is an API that a very creative caller will use. Validate everything.
- Design what happens when each limit is reached, not just the limit.
- Tell "it failed" apart from "I don't know whether it failed."

**Exercise.** Pick a tool on your server that writes data. Cut the connection right after sending the request. What does your app tell the user?
