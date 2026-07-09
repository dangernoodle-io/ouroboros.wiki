## backlog

Create, update, or delete backlog items (write-only).

```
backlog(entries?[], delete_ids?[])
```

Modes:
- **delete_ids=[]** — batch delete items by ID
- **entries=[{...}]** — batch create/update; `id` present = update, absent = create

Create entry fields: `{project, priority, title, description?, notes?, component?, edges?[]}`
Update entry fields: `{id, priority?, title?, description?, notes?, status?, component?, edges?[]}`

- **priority** — P0 (critical/blocking) through P6 (someday/maybe)
- **status** — `open` or `done`
- **component** — subproject/plugin tag (e.g., `ouroboros-mcp`)
- **edges** — `[{label, target}]`; creates an edge from the item being written to `target` (another item id). `label` is `blocks`, `relates`, or `explains`. This is the primary, inline way to record edges — link at creation time, when the reason ("filing this because X is blocked on it") is in hand. Retrofits: CLI `ouroboros link`/`ouroboros unlink` (see [[CLI]]).

Item IDs: auto-generated as `<project-prefix>-<seq>` (e.g., `AC-1`, `AC-2`)

Deleting an item cascade-removes every edge referencing it (as source or target).

## get

Retrieve items by ID or filters. Returns summaries by default. **Requires `domain: "backlog"`**.

```
get(domain, ids?[], projects?[], priority_min?, priority_max?, status?, component?, limit?, verbose?)
```

Modes:
- **ids=[]** — batch fetch full items by ID (omits misses)
- **Filters** — list summaries

- **projects** — array of project names to filter
- **priority_min / priority_max** — filter range (e.g., `priority_min: "P0"`, `priority_max: "P2"`)
- **status** — `open` or `done`
- **component** — subproject/plugin tag
- **limit** — default 10, max 500
- **verbose** — include notes (default false)

## search

Full-text search across item titles, descriptions, and notes. **Requires `domain: "backlog"`**.

```
search(domain, query, projects?[], priority_min?, priority_max?, status?, component?, limit?)
```

- **query** — search string over title/description/notes
- **projects** — array of project names to filter
- **priority_min / priority_max** — filter range
- **status** — `open` or `done`
- **component** — subproject/plugin tag
- **limit** — default 10, max 500

`get` with `verbose: true` includes an `edges` array sidecar (every edge touching the item, as source or target) alongside notes; omitted when `verbose` is false.

> **Note:** Project, plan, and config management are CLI-only. See [[CLI]] for `ouroboros project`, `ouroboros plan`, `ouroboros config`, and `ouroboros link`/`unlink` usage.
