# AGENTS.md

## Cursor Cloud specific instructions

This is a **MkDocs documentation site** (static site generator for Markdown docs). It contains Chinese-language technical notes about rCore (an educational OS kernel from Tsinghua University).

### Services

| Service | Command | Notes |
|---|---|---|
| MkDocs dev server | `mkdocs serve` | Runs at `http://127.0.0.1:8000` with hot-reload. Use `-a 0.0.0.0:8000` to bind all interfaces. |

### Key commands

- **Build**: `mkdocs build` — generates static HTML in `./site/`
- **Dev server**: `mkdocs serve` — starts local dev server with live reload
- **Lint/test**: No linting or test framework is configured. Validate by running `mkdocs build` and checking for warnings.

### Caveats

- `mkdocs` is installed to `~/.local/bin` via `pip install --user`. Ensure `~/.local/bin` is on `PATH`.
- The `site/` directory is a build artifact and should not be committed.
- Some docs reference local image paths (e.g. `../../../../Downloads/...`) that don't exist in the repo — `mkdocs build` will emit warnings for these; this is expected.
