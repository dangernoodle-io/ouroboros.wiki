## project

Create a project or list all. Projects have auto-derived prefixes (e.g., `acme-corp` → `AC`).

```
project(name?)
```

- No args: list all projects
- **name** — create new project with this name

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

## plan

Manage implementation plans. Mode is auto-detected from inputs.

```
plan(ids?[], entries?[], projects?[], status?)
```

Modes:
- **ids=[]** — batch fetch full plans by ID
- **entries=[{...}]** — batch create/update; `id` present = update, absent = create
- **Filters** — list all plans

Create entry fields: `{title, content?, project?, item_id?}`
Update entry fields: `{id, title?, content?, status?}`

- **status** — `draft` → `active` → `complete` (default `draft`)
- **projects** — array of project names to filter
- **project** (in entry) — link to a project
- **item_id** (in entry) — link to a backlog item

## config

Get or set configuration.

```
config(key?, value?)
```

- No args: list all config
- **key only** — get one config value
- **key + value** — set a value
