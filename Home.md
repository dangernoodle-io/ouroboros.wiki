MCP server for persistent project knowledge base and backlog management. Stores decisions, facts, notes, and relations across conversations.

## Tools

MCP surface is intentionally narrow (4 tools); operator-style ops are CLI-only.

### Knowledge Base

- [[Knowledge-Base#put]] — Create or update a document (upserts by type+project+category+title)
- [[Knowledge-Base#get]] — Retrieve by ID (full content) or list with filters (summaries)
- [[Knowledge-Base#search]] — Full-text search across all entries

### Backlog

- [[Backlog#item]] — Manage backlog items (create, get, update, list by status/priority)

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
