MCP server for persistent project knowledge base and backlog management. Stores decisions, facts, notes, and relations across conversations.

## Tools

MCP surface is intentionally narrow (4 tools); operator-style ops are CLI-only.

### Knowledge Base

- [[Knowledge-Base#kb]] — Create or update a KB document (write; upserts by type+project+category+title)

### Reads (shared, require an explicit `domain`)

- [[Knowledge-Base#get]] — Retrieve by ID or list with filters (`domain: kb|backlog`)
- [[Knowledge-Base#search]] — Full-text search (`domain: kb|backlog`)

### Backlog

- [[Backlog#backlog]] — Create, update, or delete backlog items (write)
- Read/search backlog items via `get`/`search` with `domain: backlog`

### CLI-only operations

Use `ouroboros <cmd> --help` for full usage.

- `ouroboros project` — create/get/list/rename/delete projects
- `ouroboros plan` — create/get/list/update implementation plans
- `ouroboros config` — get/set/list configuration
- `ouroboros kb delete` — remove a KB document by ID
- `ouroboros export` — export KB to markdown
- `ouroboros import` — import documents from JSON

## Reference

- [[Configuration]] — Environment variables, bootstrap.json, and database path
- [[CLI]] — CLI subcommands reference
