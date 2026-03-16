# AGENTS.md

## Cursor Cloud specific instructions

This is a **MkDocs documentation site** (Python-based static site generator) documenting rCore OS tutorials in Chinese.

### Services

| Service | Command | Notes |
|---|---|---|
| MkDocs dev server | `mkdocs serve -a 0.0.0.0:8000` | Serves at http://localhost:8000 with live reload |

### Key commands

- **Build**: `mkdocs build` (generates static site in `./site/`)
- **Dev server**: `mkdocs serve` (default port 8000, supports live reload)
- **Lint/validate**: `mkdocs build --strict` (treats warnings as errors)

### Caveats

- `mkdocs` is installed as a user-level pip package; ensure `~/.local/bin` is on `PATH` (add `export PATH="$HOME/.local/bin:$PATH"` if needed).
- The build produces two warnings about broken image links in `ch4地址空间.md` referencing `../../../../Downloads/*.png` — these are pre-existing and not caused by environment setup.
- There is no `requirements.txt`; the only Python dependency is `mkdocs`.
