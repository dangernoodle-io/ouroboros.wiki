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

## kb

Manage knowledge base documents — a cobra noun group; bare `ouroboros kb` shows help. Verb subcommands:

### kb write

Create or update KB documents (CLI for hook integration). This is the write action — bare `kb` no longer writes (OU-334 breaking change).

```bash
ouroboros kb write --project <name> --type <type> --title <title> --content <text> [--notes <text>] [--category <cat>] [--tags <tag,...>]
ouroboros kb write --stdin
```

- **--type** — `decision`, `fact`, `note`, `plan`, or `relation`
- **--stdin** — read a JSON array or `{documents:[...]}` from stdin (batch mode); upserts by type+project+category+title when id is absent

### kb list

List/filter knowledge base documents (built on the shared `internal/query` read core; coexists with `ls kb`).

```bash
ouroboros kb list [--project <name>...] [--type <type>] [--category <cat>] [--tag <tag>...] [--since <cutoff>] [--sort created] [--limit N] [--json]
```

- **--project** — repeatable
- **--tag** — repeatable
- **--since** — duration (`24h`, `7d`), date, or RFC3339 cutoff; filters on `updated_at` (kb summaries carry no separate created timestamp)
- **--sort created** — newest-first by `updated_at`; default is insertion order

### kb get

Fetch knowledge base documents by id.

```bash
ouroboros kb get <id> [<id>...] [--verbose] [--json]
```

- **--verbose** — include notes + edges sidecar
- An id with no matching document is silently omitted (not an error); an id string that isn't an integer is rejected

### kb search

Full-text search knowledge base documents.

```bash
ouroboros kb search <text> [--project <name>] [--type <type>] [--category <cat>] [--limit N] [--json]
```

### kb delete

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
