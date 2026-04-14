## put
Create or update a knowledge entry. Upserts by `type+project+category+title` to avoid duplicates.

```
put(type, project, title, content?, category?, metadata?, tags?)
```

- **type** — Entry type: `decision`, `fact`, `note`, `relation`, etc.
- **project** — Project name (auto-derived from `git rev-parse --show-toplevel`)
- **title** — Summary (for decisions) or key (for facts)
- **content** — Body text, rationale, implementation details
- **category** — Grouping within a project
- **metadata** — JSON string of additional attributes
- **tags** — Array of string tags

## get
Retrieve entries. By ID returns full content; with filters returns summaries (to save tokens).

```
get(id?, type?, project?, category?, query?, tags?, limit?)
```

- **id** — Document ID for full detail
- **type** / **project** / **category** — Filters
- **query** — Full-text search within filters
- **tags** — All tags must match
- **limit** — Max results (default 50, max 500)

## search
Full-text search across all documents. Returns summaries only.

```
search(query, type?, project?, limit?)
```

## delete
Remove a document by ID.

```
delete(id)
```

## export
Export knowledge base to markdown.

```
export(project?, type?)
```

## import
Import knowledge entries from JSON file content.

```
import(content, project?)
```
