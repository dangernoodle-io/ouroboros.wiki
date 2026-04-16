## query

Direct database query for hook integration.

```bash
ouroboros query --project <name> [--type <type>] [--limit N]
```

## items

List backlog items for hook integration.

```bash
ouroboros items --project <name> [--status <status>] [--priority-min <P0-P6>] [--priority-max <P0-P6>]
```

- **--project** — project name (required)
- **--status** — filter by status (`open` or `done`)
- **--priority-min / --priority-max** — filter priority range
