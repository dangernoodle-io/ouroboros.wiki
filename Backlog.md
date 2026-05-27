## item

Manage backlog items. Mode is auto-detected from inputs.

```
item(ids?[], entries?[], delete_ids?[], projects?[], priority_min?, priority_max?, status?, component?, verbose?)
```

Modes:
- **delete_ids=[]** — batch delete items by ID
- **ids=[]** — batch fetch full items by ID (omits misses)
- **entries=[{...}]** — batch create/update; `id` present = update, absent = create
- **Filters** — list summaries

Create entry fields: `{project, priority, title, description?, notes?, component?}`
Update entry fields: `{id, priority?, title?, description?, notes?, status?, component?}`

- **priority** — P0 (critical/blocking) through P6 (someday/maybe)
- **status** — `open` or `done`
- **component** — subproject/plugin tag (e.g., `ouroboros-mcp`)
- **projects** — array of project names to filter
- **priority_min / priority_max** — filter range (e.g., `priority_min: "P0"`, `priority_max: "P2"`)
- **verbose** — include notes (default false)

Item IDs: auto-generated as `<project-prefix>-<seq>` (e.g., `AC-1`, `AC-2`)

> **Note:** Project, plan, and config management are CLI-only. See [[CLI]] for `ouroboros project`, `ouroboros plan`, and `ouroboros config` usage.
