# API Requests

Use this reference when building `ntn api` commands.

## Discovery First

Inspect the API surface before constructing a request:

```bash
ntn api ls
ntn api ls --json
ntn api v1/comments --help
ntn api v1/comments --spec -X POST
ntn api v1/comments --docs -X POST
```

If an endpoint supports several HTTP methods, pass `-X` so the CLI knows which operation to inspect.

## Request Basics

Pass a Notion API path after `ntn api`. The leading slash is optional:

```bash
ntn api v1/pages/$PAGE_ID
ntn api /v1/pages/$PAGE_ID
```

Without body input, the CLI sends `GET`. With body input, it defaults to `POST`. Override when needed:

```bash
ntn api "v1/pages/$PAGE_ID" -X PATCH archived:=true
```

## Inline Syntax

| Form | Meaning | Example |
| --- | --- | --- |
| `path=value` | Body field as a string | `query=roadmap` |
| `path:=json` | Body field parsed as JSON | `archived:=true` |
| `name==value` | Query parameter | `page_size==100` |
| `Header:Value` | Request header | `Accept:application/json` |

Use `=` for strings and `:=` for JSON typed values such as booleans, numbers, objects, arrays, and `null`.

Nested body fields can use bracket or dot notation:

```bash
ntn api v1/pages \
  parent[page_id]="$PARENT_PAGE_ID" \
  properties.Name.title[0].text.content="Meeting notes"
```

Use bracket notation for property names with spaces or punctuation:

```bash
ntn api "v1/pages/$PAGE_ID" -X PATCH \
  properties[Build version][rich_text][0][text][content]="2026.05.15"
```

## JSON Bodies

For larger bodies, use stdin or `--data` instead of many inline fields:

```bash
ntn api v1/pages < create-page.json
ntn api v1/search --data '{"query":"roadmap","page_size":10}'
```

Only use one body source per request: stdin JSON, `--data`, or inline body fields.

## API Version

For a single request:

```bash
ntn api v1/users/me --notion-version 2026-03-11
```

For a shell session:

```bash
export NOTION_API_VERSION=2026-03-11
ntn api v1/users/me
```

## Debugging

Use verbose output to inspect request and response metadata:

```bash
ntn --verbose api v1/pages/$PAGE_ID
```

The CLI redacts `Authorization` in normal verbose mode. Do not use `--unsafe-verbose` unless the user explicitly accepts the risk that the bearer token may appear in output.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Request unexpectedly used `POST` | Body input, stdin JSON, or `--data` changed the default method. Use `-X`. |
| Wrong JSON type | Use `:=` for booleans, numbers, arrays, objects, and `null`. |
| Body path is hard to read | Prefer bracket notation. |
| `--spec` or `--docs` is ambiguous | Add `-X GET`, `-X POST`, `-X PATCH`, or the required method. |
| Body sources conflict | Use only one of stdin JSON, `--data`, or inline body fields. |
