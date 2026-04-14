## project
Create a project or list all. Projects have auto-derived prefixes (e.g., `acme-corp` → `AC`).

```
project(name?)
```

- No args: list all projects
- **name** — Create new project with this name

## item
Manage backlog items. Mode is auto-detected from inputs.

```
item(id?, project?, priority?, title?, description?, status?, priority_min?, priority_max?)
```

Modes:
- **id + fields** → Update an existing item
- **id only** → Get full detail
- **project + priority + title** → Create new item (status defaults to "open")
- **Filters only** → List summaries

- **priority** — P0 (critical/blocking) through P6 (someday/maybe)
- **status** — `open` or `done` (set `status: "done"` to close)
- **priority_min / priority_max** — Filter range (e.g., `priority_min: "P0"`, `priority_max: "P2"`)

Item IDs: auto-generated as `<project-prefix>-<seq>` (e.g., `AC-1`, `AC-2`)

## plan
Manage implementation plans. Mode is auto-detected from inputs.

```
plan(id?, title?, content?, status?, project?, item_id?)
```

Modes:
- **id + fields** → Update
- **id only** → Get full plan
- **title (no id)** → Create new plan
- **No id or title** → List all plans

- **status** — `draft` → `active` → `complete` (default `draft`)
- **project** — Link to a project
- **item_id** — Link to a backlog item

## config
Get or set configuration. One per call.

```
config(key?, value?)
```

- No args: list all config
- **key only** — Get one config value
- **key + value** — Set a value
