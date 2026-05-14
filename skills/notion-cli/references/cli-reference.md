# CLI Reference

Compact reference for common `ntn` commands. Run `ntn <command> --help` for live details.

## Global

```bash
ntn --version
ntn --help
ntn --verbose <command>
ntn <command> --workers-config-file ./workers.json
```

Global environment:

| Variable | Purpose |
| --- | --- |
| `NOTION_API_TOKEN` | API token for authentication. |
| `NOTION_KEYRING` | Set `0` for file-based auth. |
| `NOTION_WORKSPACE_ID` | Workspace ID to operate on. |
| `NOTION_WORKERS_CONFIG_FILE` | Worker config path. |
| `NOTION_API_VERSION` | API version for requests. |

## Authentication and Diagnostics

```bash
ntn login
ntn logout
ntn doctor
ntn update
```

## API

```bash
ntn api <path>
ntn api ls
ntn api <path> --help
ntn api <path> --docs -X <METHOD>
ntn api <path> --spec -X <METHOD>
```

## Pages

```bash
ntn pages get <page-id>
ntn pages get <page-id> --json
ntn pages create --parent page:<id> --content "Markdown"
ntn pages create --parent data-source:<id>
ntn pages update <page-id> --content "Markdown"
ntn pages update <page-id> --allow-deleting-content
ntn pages trash <page-id> --yes
```

Confirm before update, trash, or content deletion operations.

## Data Sources

```bash
ntn datasources query <data-source-id>
ntn datasources query <data-source-id> --limit 50 --json
ntn datasources query <data-source-id> --start-cursor "$NEXT_CURSOR"
ntn datasources query <data-source-id> --filter '{"property":"Status","select":{"equals":"Open"}}'
ntn datasources query <data-source-id> --filter-file filter.json
ntn datasources resolve <database-id>
```

## Files

```bash
ntn files create < ./file.png
ntn files create --json < ./file.png
ntn files create --plain < ./file.png
ntn files create --external-url https://example.com/file.png --filename file.png
ntn files get <upload-id>
ntn files list
```

## Workers

```bash
ntn workers new [directory]
ntn workers deploy
ntn workers list
ntn workers ls
ntn workers get [worker-id]
ntn workers create --name <name>
ntn workers delete [worker-id]
ntn workers exec <key> -d '{"input":true}'
ntn workers capabilities list
ntn workers tui
```

Common flags:

```bash
--json
--plain
--worker-id <id>
```

## Workers Env

```bash
ntn workers env set KEY=value
ntn workers env list
ntn workers env unset KEY
ntn workers env pull
ntn workers env push
```

## Workers Sync

```bash
ntn workers sync status [key]
ntn workers sync trigger <key>
ntn workers sync trigger <key> --preview
ntn workers sync pause <key>
ntn workers sync resume <key>
ntn workers sync state get <key>
ntn workers sync state reset <key>
```

## Workers Runs, Webhooks, OAuth

```bash
ntn workers runs list
ntn workers runs logs <run-id>
ntn workers webhooks list [worker-id]
ntn workers oauth start <key>
ntn workers oauth token <key>
ntn workers oauth show-redirect-url
```
