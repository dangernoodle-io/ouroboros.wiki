## roadmap

Mutate per-project roadmap (singleton). Roadmaps organize work across four sections: now (active), next (planned), parked (blocked or deferred), and done (completed). Reads via `get`/`search` with `domain: roadmap`; writes via the `roadmap` tool.

```
roadmap(op, project, section?, to?, id?, title?, body?, component?, why?, resume_trigger?, kb?[], ticket?[], blocked_by?[])
```

### Operations

- **op** (required) — `add`, `update`, `move`, `done`, or `remove`
- **project** (required) — project name (roadmap is a per-project singleton)

### Add

Create a new roadmap item in a section.

```
roadmap(op="add", project, section, title, body?, component?, why?, resume_trigger?, kb?[], ticket?[], blocked_by?[])
```

- **section** — `now`, `next`, `parked`, or `done`
- **title** — item title (required)
- **body** — item description
- **component** — subproject/plugin tag
- **why** — reason for parking (parked section only)
- **resume_trigger** — condition to resume (parked section)
- **kb** — array of related KB doc IDs
- **ticket** — array of ticket references (e.g., `["AC-1", "GH-42"]`)
- **blocked_by** — array of cross-project blockers: `{project, ref, note?}` (e.g., `[{project: "breadboard", ref: "bb#523"}]`)

Returns: `{id, section}`

### Update

Update an item's fields (all optional; only changed fields need to be specified).

```
roadmap(op="update", project, id, title?, body?, component?, why?, resume_trigger?, kb?[], ticket?[], blocked_by?[])
```

- **id** — item ID (required)
- **title**, **body**, **component** — fields to update
- **why**, **resume_trigger** — parked item details
- **kb**, **ticket**, **blocked_by** — replace existing arrays

Returns: `{id}`

### Move

Move an item to a different section.

```
roadmap(op="move", project, id, to)
```

- **id** — item ID (required)
- **to** — target section: `now`, `next`, `parked`, or `done` (required)

Returns: `{id, section}`

### Done

Mark an item complete (moves to done section).

```
roadmap(op="done", project, id)
```

- **id** — item ID (required)

Returns: `{id, section: "done"}`

### Remove

Delete an item.

```
roadmap(op="remove", project, id)
```

- **id** — item ID (required)

Returns: `{id, removed: true}`

## get

Retrieve a roadmap by project. Returns structured JSON (default) or Markdown. **Requires `domain: "roadmap"`**.

```
get(domain="roadmap", projects?[], format?, verbose?)
```

- **projects** — array with project name; `projects[0]` is required
- **format** — `structured` (default, JSON) or `md` (Markdown render)
- **verbose** — include notes (default false)

Example — fetch roadmap as Markdown:
```json
{
  "domain": "roadmap",
  "projects": ["acme-corp"],
  "format": "md"
}
```

## search

Full-text search across roadmap documents (type=roadmap, indexed by project). **Requires `domain: "roadmap"`**.

```
search(domain="roadmap", query, projects?[], limit?)
```

- **query** — search string over item titles and bodies
- **projects** — array of project names to filter
- **limit** — default 10, max 500

Example:
```json
{
  "domain": "roadmap",
  "query": "async telemetry",
  "projects": ["breadboard"]
}
```

> **Note:** `ouroboros roadmap show <project>` renders the roadmap as Markdown from the CLI. Use `roadmap add/update/move/done/remove` to mutate from the command line — see `ouroboros roadmap --help` for full usage.
