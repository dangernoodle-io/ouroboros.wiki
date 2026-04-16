Default SQLite path: `~/.local/share/ouroboros/kb.db`

Environment variables:

| Var | Description |
|-----|-------------|
| `PROJECT_KB_PATH` | SQLite database path (primary) |
| `QM_DB_PATH` | SQLite database path (fallback alias) |
| `QM_BACKUP_MODE` | Backup strategy: `none`, `dedicated`, or `shared` (default `none`) |
| `QM_GIT_REPO` | Git repository path for backups |
| `QM_SPARSE_PATH` | Sparse checkout directory (shared backup mode) |
