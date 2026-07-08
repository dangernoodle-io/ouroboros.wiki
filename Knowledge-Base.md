## kb

Create or update knowledge entries (batch). Upserts by `type+project+category+title`.

```
kb(entries[])
```

Each entry: `{type, project, title, content?, notes?, category?, tags?, metadata?}`

- **type** — `decision`, `fact`, `note`, `relation`
- **project** — project name (upsert key component)
- **title** — concise, searchable (upsert key component)
- **content** — body text, ≤500 chars
- **notes** — unlimited narrative; shown only with `verbose=true`
- **category** — grouping within a project (upsert key component)
- **tags** — string array
- **metadata** — key-value map

## get

Retrieve entries by ID or filters. Returns summaries by default. **Requires `domain: "kb"`**.

```
get(domain, ids?[], types?[], projects?[], categories?[], query?, tags?[], limit?, verbose?)
```

Modes:
- **ids=[]** — batch fetch full documents by ID (omits misses)
- **Filters** — list summaries matching types/projects/categories/query/tags

- **types** — array of entry types to filter (e.g., `["decision", "fact"]`)
- **categories** — array of categories to filter (e.g., `["arch", "ops"]`)
- **projects** — array of project names to filter
- **limit** — default 10, max 500
- **verbose** — include notes (default false)

Summary responses use date-only `updated_at` (`YYYY-MM-DD`). Fields `project_id` and `component` are omitted when empty.

Example — list architecture decisions:
```json
{
  "domain": "kb",
  "types": ["decision"],
  "categories": ["arch"],
  "projects": ["ouroboros"]
}
```

## search

Full-text search (FTS5) across all documents. Returns summaries. **Requires `domain: "kb"`**.

```
search(domain, query?, queries?[], types?[], projects?[], categories?[], limit?)
```

Modes:
- **query** — single search string
- **queries=[]** — batch search; response is positional `[[...], [...]]`

- **types** — array of entry types to filter
- **categories** — array of categories to filter
- **projects** — array of project names to filter
- **limit** — per query, default 10, max 500

Example — search for decisions in a specific category:
```json
{
  "domain": "kb",
  "query": "database schema",
  "types": ["decision"],
  "categories": ["arch"]
}
```

> **Note:** `delete`, `export`, and `import` are CLI-only operations. See [[CLI]] for usage.
