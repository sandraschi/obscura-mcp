# AGENTS.md — obscura-mcp

FastMCP 3.2 server exposing the Obscura Rust headless browser engine to AI agents.

## Architecture

- **`src/obscura_mcp/server.py`**: Main FastMCP entry point. Defines `fetch_page`, `scrape_batch`, `get_obscura_status` tools, and `fetch_with_obscura` Python helper.
- **Engine Binary**: Located at `d:\Dev\repos\external\obscura\target\release\obscura.exe`.

## Conventions

- Python 3.11+ managed with `uv`.
- Uses `FastMCP` framework.
- Standard linting via `ruff`.


## Fleet rules: line endings and branches

- Line endings are LF only (UTF-8, no BOM); only `.bat` and `.cmd` keep CRLF. The repo's
  `.gitattributes` (`* text=auto eol=lf`) and `.editorconfig` enforce this; do not remove or
  loosen them. If a tool wrote CRLF, convert your own files back to LF before committing, and
  never commit a whole-file line-ending diff.
- One trunk: work on the default branch. Do not leave `agent/*`, feature or WIP branches behind.
  If a risky change needs isolation, use a short-lived branch or worktree, rebase it onto the
  trunk, merge it and delete it before you finish.
- Before pushing, `git fetch` and rebase onto the remote trunk. Never force-push the trunk.
- Full rules: `mcp-central-docs/templates/agent_kit/AGENTS.md` and
  `mcp-central-docs/standards/GIT_AND_GITHUB.md`.
