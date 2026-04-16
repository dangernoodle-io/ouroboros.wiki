## query

Direct database query for hook integration.

```bash
ouroboros query [--project <name>] [--type <type>] [--search <query>] [--limit N]
```

- **--project** — project name filter
- **--type** — document type filter
- **--search** — full-text search query
- **--limit** — max results (default 10)

## items

List backlog items for hook integration.

```bash
ouroboros items [--project <name>] [--status <status>]
```

- **--project** — project name filter
- **--status** — status filter: `open` or `done` (default `open`)
