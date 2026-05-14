# Authentication and Installation

Use this reference when installing `ntn`, choosing an authentication method, checking workspace targeting, or diagnosing CLI setup.

## Install

Recommended installer:

```bash
curl -fsSL https://ntn.dev | bash
ntn --version
```

Alternative npm install:

```bash
npm install --global ntn
```

The npm path requires Node.js 22 or newer and npm 10 or newer. The CLI is available for macOS and Linux on x64 and arm64. Windows support was documented as pending in the official CLI installation page on 2026-05-15.

Enable shell completions when useful:

```bash
ntn completions bash
ntn completions zsh
ntn completions fish
ntn completions powershell
ntn completions elvish
```

## Auth Decision

Check for token-based auth first:

```bash
if [ -n "${NOTION_API_TOKEN:-}" ]; then echo "NOTION_API_TOKEN is set"; else echo "NOTION_API_TOKEN is not set"; fi
```

Do not print the token value in chat or logs. If it is set, prefer using it. `NOTION_API_TOKEN` takes precedence over credentials stored by `ntn login`.

For interactive local use:

```bash
ntn login
ntn doctor
```

`ntn login` opens a browser authorization flow. The user should confirm that the browser code matches the terminal code before approval. Guests and restricted members cannot log in with the CLI; full workspace membership is required.

For remote machines, containers, or CI, prefer a personal access token:

```bash
export NOTION_API_TOKEN=ntn_xxx
ntn api v1/users/me
```

## Workspace Targeting

To target a workspace for a single command:

```bash
NOTION_WORKSPACE_ID=<workspace-id> ntn api v1/users/me
```

Use `ntn doctor` for setup health checks. If workspace IDs are needed, inspect CLI diagnostics output and avoid exposing secrets.

## Credential Storage

By default, tokens from `ntn login` live in the OS credential store under the service name `notion-cli`, keyed by workspace ID.

Config files live under `NOTION_HOME` when set, otherwise under the standard Notion config fallback paths.

For systems without a usable keychain:

```bash
NOTION_KEYRING=0 ntn login
```

This stores auth in a JSON file. Treat it as a secret and do not commit it.

## Environment Variables

| Variable | Purpose |
| --- | --- |
| `NOTION_API_TOKEN` | Bearer token for API and CLI auth; overrides keychain auth. |
| `NOTION_WORKSPACE_ID` | Select workspace for a command. |
| `NOTION_KEYRING` | Set to `0` to use file-based auth instead of OS keychain. |
| `NOTION_HOME` | Override config directory. |
| `NOTION_API_VERSION` | Select API version for API requests. |
| `NOTION_WORKERS_CONFIG_FILE` | Select a `workers.json` file. |

## Safety

Never commit tokens, `.env` files, keychain exports, or unredacted verbose logs. Use a separate PAT per script, tool, or environment so it can be revoked without breaking unrelated workflows.
