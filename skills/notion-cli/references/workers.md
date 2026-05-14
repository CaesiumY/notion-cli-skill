# Workers

Use this reference for Notion Worker projects, capabilities, secrets, syncs, webhooks, and agent tools.

## Overview

Notion Workers are Node/TypeScript programs deployed with `ntn workers deploy`. A worker exports a `Worker` instance and registers capabilities such as tools, syncs, and webhooks.

Typical workflow:

```bash
ntn workers new
ntn workers deploy
ntn workers exec sayHello -d '{"name":"World"}'
```

Workers require Node.js 22 or newer and npm 10 or newer for local development.

## Common Commands

```bash
ntn workers new [directory]
ntn workers deploy
ntn workers list
ntn workers get [worker-id]
ntn workers exec <capability-key> -d '{"example":true}'
ntn workers capabilities list
ntn workers tui
```

Worker-targeting commands resolve worker IDs from:

1. `--worker-id` or a positional worker ID.
2. `workers.json` in the current directory.

Use `--json` for machine-readable output and `--plain` for tab-separated output where supported.

## Deploy

Deploy from the worker project directory:

```bash
ntn workers deploy
```

When creating a new worker, pass a name if the command requires it:

```bash
ntn workers deploy --name "my-worker"
```

Confirm before deploys because they change hosted behavior.

## Execute Capabilities

Hosted execution:

```bash
ntn workers exec <key> -d '{"input":true}'
```

Local execution:

```bash
ntn workers exec <key> --local -d '{"input":true}'
ntn workers exec <key> --local --dotenv .env.local -d '{"input":true}'
ntn workers exec <key> --local --no-dotenv -d '{"input":true}'
```

The local runner loads `.env` by default. Do not commit `.env` files.

## Secrets

Set and inspect secret keys:

```bash
ntn workers env set API_KEY=your-secret
ntn workers env list
ntn workers env unset API_KEY
```

Pull or push local env files:

```bash
ntn workers env pull
ntn workers env pull --file=.env.local
ntn workers env push
ntn workers env push --file=.env.local
```

Values are write-only remotely. Never print secret values in chat. Confirm before `env push`, because it updates hosted Worker secrets.

## Syncs

```bash
ntn workers sync status [capability-key]
ntn workers sync trigger <key>
ntn workers sync trigger <key> --preview
ntn workers sync pause <key>
ntn workers sync resume <key>
ntn workers sync state get <key>
ntn workers sync state reset <key>
```

Confirm before triggering non-preview syncs, pausing/resuming schedules, or resetting state.

## Webhooks, Runs, OAuth

```bash
ntn workers webhooks list [worker-id]
ntn workers runs list
ntn workers runs logs <run-id>
ntn workers oauth start <key>
ntn workers oauth token <key>
ntn workers oauth show-redirect-url
```

Treat OAuth access tokens and run logs as sensitive.

## Agent Tool Authoring

Minimal tool shape:

```ts
import { Worker } from "@notionhq/workers";
import { j } from "@notionhq/workers/schema-builder";

const worker = new Worker();
export default worker;

worker.tool("lookupCustomer", {
  title: "Lookup Customer",
  description: "Find a customer by email address.",
  schema: j.object({
    email: j.email().describe("The customer's email address."),
  }),
  hints: { readOnlyHint: true },
  execute: async ({ email }) => {
    return { email, found: false };
  },
});
```

Guidelines:

- Choose stable, specific capability keys.
- Keep `title` short.
- Write `description` as a narrow instruction boundary.
- Use `.describe()` on every input field.
- Use `.nullable()` for optional fields and handle `null` explicitly.
- Prefer structured JSON output. Add `outputSchema` when the shape is predictable.
- Set `hints: { readOnlyHint: true }` for tools with no side effects.
- Use the `context.notion` client for Notion API calls inside hosted tools.
- Store external API credentials as Worker secrets or use OAuth for user authorization.
