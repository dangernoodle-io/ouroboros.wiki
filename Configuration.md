Default SQLite path: `~/.local/share/ouroboros/kb.db`

## Environment variables

### Database

| Var | Description |
|-----|-------------|
| `PROJECT_KB_PATH` | SQLite database path (primary) |
| `QM_DB_PATH` | SQLite database path (fallback alias) |

### Backup

| Var | Description |
|-----|-------------|
| `QM_BACKUP_MODE` | Backup strategy: `none`, `dedicated`, or `shared` (default `none`) |
| `QM_GIT_REPO` | Git repository path for backups |
| `QM_SPARSE_PATH` | Sparse checkout directory (shared backup mode) |

### Hook observability (plugin only)

Hook scripts write structured JSON logs to `~/.ouroboros/hooks.log` with automatic rotation.

| Var | Description |
|-----|-------------|
| `OUROBOROS_HOOK_LOG` | Set to `0`, `false`, or `off` to disable hook logging (enabled by default) |
| `OUROBOROS_HOOK_LOG_MAX_SIZE` | Max log file size in bytes before rotation (default `5242880` / 5 MB) |
| `OUROBOROS_HOOK_LOG_MAX_FILES` | Number of rotated backup files to keep (default `1`) |
