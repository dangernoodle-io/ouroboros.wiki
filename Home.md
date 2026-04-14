MCP server for persistent project knowledge base and backlog management. Stores decisions, facts, notes, and relations across conversations.

## Tools

### Knowledge Base

- [[Knowledge-Base#put]] — Create or update a document (upserts by type+project+category+title)
- [[Knowledge-Base#get]] — Retrieve by ID (full content) or list with filters (summaries)
- [[Knowledge-Base#search]] — Full-text search across all entries
- [[Knowledge-Base#delete]] — Remove a document by ID
- [[Knowledge-Base#export]] — Export KB to markdown (filters by project/type)
- [[Knowledge-Base#import]] — Import knowledge entries from JSON

### Backlog

- [[Backlog#project]] — Create projects or list all (auto-derives prefix from name)
- [[Backlog#item]] — Manage backlog items (create, get, update, list by status/priority)
- [[Backlog#plan]] — Create implementation plans, link to projects/items
- [[Backlog#config]] — Key-value settings storage

## Reference

- [[Configuration]] — Environment variables and database path
- [[CLI]] — Direct database query subcommand
