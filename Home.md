MCP server for persistent project knowledge base and backlog management. Stores decisions, facts, notes, and relations across conversations. Tracks work items, implementation plans, and per-project roadmaps.

## Tools

MCP surface is intentionally narrow (5 tools); operator-style ops are CLI-only.

### Knowledge Base

- [[Knowledge-Base#kb]] — Create or update a KB document (write; upserts by type+project+category+title)

### Reads (shared, require an explicit `domain`)

- [[Knowledge-Base#get]] — Retrieve by ID or list with filters (`domain: kb|backlog|roadmap`)
- [[Knowledge-Base#search]] — Full-text search (`domain: kb|backlog|roadmap`)

### Backlog

- [[Backlog#backlog]] — Create, update, or delete backlog items (write)
- Read/search backlog items via `get`/`search` with `domain: backlog`

### Roadmap

- [[Roadmap#roadmap]] — Mutate per-project roadmaps (now/next/parked/done sections via op=add|update|move|done|remove)
- Read/search roadmaps via `get`/`search` with `domain: roadmap`

### CLI-only operations

Use `ouroboros <cmd> --help` for full usage.

- `ouroboros project` — create/get/list/rename/delete projects
- `ouroboros plan` — create/get/list/update implementation plans
- `ouroboros config` — get/set/list configuration
- `ouroboros kb delete` — remove a KB document by ID
- `ouroboros roadmap` — show/add/update/move/done/remove per-project roadmap items
- `ouroboros export` — export KB to markdown
- `ouroboros import` — import documents from JSON

## Reference

- [[Roadmap]] — Per-project roadmap model and mutations
- [[Configuration]] — Environment variables, bootstrap.json, and database path
- [[CLI]] — CLI subcommands reference
