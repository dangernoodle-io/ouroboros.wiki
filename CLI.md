## query

Direct database query for hook integration.

```bash
ouroboros query [--project <name>] [--type <type>] [--search <query>] [--limit N]
```

- **--project** — project name filter
- **--type** — document type filter
- **--search** — full-text search query
- **--limit** — max results (default 10)

## backlog

List backlog items for hook integration.

```bash
ouroboros backlog [--project <name>] [--status <status>]
```

- **--project** — project name filter
- **--status** — status filter: `open` or `done` (default `open`)

## project

Manage projects. Prefix is auto-derived from name (e.g., `acme-corp` → `AC`).

```bash
ouroboros project create <name>
ouroboros project get <name>
ouroboros project list
ouroboros project rename <name> [--new-name <name>] [--new-prefix <prefix>]
ouroboros project delete <name> [--force] [--reassign-to <name>]
```

- **rename --new-name** — new project name
- **rename --new-prefix** — new prefix (1–4 chars, letter-first); at least one of `--new-name` or `--new-prefix` required
- **delete --force** — cascade-delete all children (items, plans, documents); mutually exclusive with `--reassign-to`
- **delete --reassign-to** — move children to another project before deletion

## plan

Manage implementation plans.

```bash
ouroboros plan create --project <name> --title <title> [--content <text>] [--status <status>] [--item-id <id>]
ouroboros plan get <id>
ouroboros plan update <id> [--title <title>] [--content <text>] [--status <status>]
ouroboros plan list [--project <name>] [--status <status>]
```

- **--status** — `draft` (default) → `active` → `complete`
- **--item-id** — associate plan with a backlog item ID

## config

Get or set key-value configuration.

```bash
ouroboros config get <key>
ouroboros config set <key> <value>
ouroboros config list
```

## kb delete

Remove one or more knowledge base documents by ID.

```bash
ouroboros kb delete <id> [<id>...]
```

- **id** — positive integer document ID(s); duplicates deduped
- All-or-nothing: if any id doesn't exist, nothing is deleted
- Multiple ids delete in a single transaction with one FTS rebuild

## export

Export the knowledge base to markdown.

```bash
ouroboros export [--project <name>] [--type <type>]
```

- **--project / -p** — filter to a specific project
- **--type / -t** — filter by document type (`decision`, `fact`, `note`, `relation`)

## link / unlink

Create or remove a cross-reference edge between an item and/or a KB document. Retrofit path — inline creation at write time is preferred (see [[Backlog]] `edges[]` and [[Knowledge-Base]] `[[Title]]` autolinks).

```bash
ouroboros link <src> <label> <dst>
ouroboros unlink <src> <label> <dst>
```

- **src / dst** — `type:id` refs, e.g. `item:BB-9` or `kb:123`
- **label** — `blocks`, `relates`, or `explains`

## import

Import documents from a JSON file or stdin.

```bash
ouroboros import [file] [--project <name>]
ouroboros import -          # read from stdin
```

- **file** — path to JSON file; omit or use `-` for stdin
- **--project / -p** — default project for documents that don't specify one
