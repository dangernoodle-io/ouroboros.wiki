## put

Create or update knowledge entries (batch). Upserts by `type+project+category+title`.

```
put(entries[])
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

Retrieve entries by ID or filters. Returns summaries by default.

```
get(ids?[], type?, projects?[], category?, query?, tags?[], limit?, verbose?)
```

Modes:
- **ids=[]** — batch fetch full documents by ID (omits misses)
- **Filters** — list summaries matching type/projects/category/query/tags

- **projects** — array of project names to filter
- **limit** — default 10, max 500
- **verbose** — include notes (default false)

## search

Full-text search (FTS5) across all documents. Returns summaries.

```
search(query?, queries?[], type?, projects?[], limit?)
```

Modes:
- **query** — single search string
- **queries=[]** — batch search; response is positional `[[...], [...]]`

- **projects** — array of project names to filter
- **type** — filter by entry type
- **limit** — per query, default 10, max 500

## delete

Remove a document by ID.

```
delete(id)
```

## export

Export knowledge base to markdown.

```
export(projects?[], type?)
```

- **projects** — filter to specific projects; omit for all
- **type** — filter by entry type

## import

Import knowledge entries from JSON.

```
import(content, project?)
```

- **content** — JSON string of documents
- **project** — default project for entries without one
