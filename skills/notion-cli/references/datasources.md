# Data Sources

Use this reference for Notion data source lookup, query, schema retrieval, and updates.

## Concepts

A data source is a table of pages under a Notion database. A database may have one or more data sources. Do not assume a database ID and data source ID are interchangeable.

Use both command families:

- `ntn datasources` for convenience query and resolve workflows.
- `ntn api` for full endpoint coverage and advanced request bodies.

## Find IDs

Resolve data source IDs from a database ID:

```bash
ntn datasources resolve <database-id>
```

Retrieve a database and inspect its `data_sources` array:

```bash
ntn api v1/databases/<database-id>
```

In the Notion app, users can copy a data source ID from the database settings menu under data source management.

## Retrieve Schema

```bash
ntn api v1/data_sources/<data-source-id>
```

This returns schema metadata such as properties, title, and parent information.

## Query

Convenience query:

```bash
ntn datasources query <data-source-id> --limit 50 --json
```

Filter:

```bash
ntn datasources query <data-source-id> \
  --filter '{"property":"Status","select":{"equals":"Open"}}' \
  --json
```

Paginate with the `next_cursor` from a prior response:

```bash
ntn datasources query <data-source-id> --start-cursor "$NEXT_CURSOR" --json
```

For advanced filters, sorts, and return-property control, use `ntn api`:

```bash
ntn api v1/data_sources/<data-source-id>/query \
  filter:='{"property":"Status","select":{"equals":"Open"}}' \
  sorts:='[{"property":"Priority","direction":"descending"}]' \
  page_size:=25
```

Restrict returned columns when querying large data sources:

```bash
ntn api 'v1/data_sources/<data-source-id>/query?filter_properties[]=title&filter_properties[]=Status'
```

## Create or Update

Create a data source under a database:

```bash
ntn api v1/data_sources \
  parent[type]=database_id \
  parent[database_id]=<database-id> \
  title[0][type]=text \
  title[0][text][content]="Bugs" \
  properties:='{"Name":{"title":{}},"Status":{"select":{"options":[{"name":"Open","color":"red"},{"name":"Closed","color":"green"}]}}}'
```

Patch schema or metadata:

```bash
ntn api v1/data_sources/<data-source-id> -X PATCH \
  title:='[{"type":"text","text":{"content":"Bugs (Q2)"}}]' \
  properties:='{"Assignee":{"people":{}}}'
```

Rename or remove a property:

```bash
ntn api v1/data_sources/<data-source-id> -X PATCH \
  properties:='{"Priority":{"name":"Severity"},"Notes":null}'
```

Confirm before schema-changing commands.

## Templates

List data source page templates:

```bash
ntn api v1/data_sources/<data-source-id>/templates
```

Fetch a template page:

```bash
ntn pages get <template-page-id>
```
