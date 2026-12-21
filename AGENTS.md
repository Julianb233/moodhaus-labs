# Agent instructions

## Code graphs: Graft + Graphify

Two local code graphs map this repo. Both are gitignored, built locally per checkout, and never committed.

**Graft** (`graft/`, `@nanonets/graft`, fleet pin 0.18.0; ignore the upgrade nag) gives ranked file:line answers to "where is X / what handles Y?". Before exploring code:

```bash
command -v graft && graft --version
DO_NOT_TRACK=1 graft check
# Only when check reports OK:
DO_NOT_TRACK=1 graft ask --no-refresh "<task>"
DO_NOT_TRACK=1 graft skeleton <file>
DO_NOT_TRACK=1 graft callers <Symbol>
```

If `check` reports `NO GRAPH` or `STALE`: in a worktree, run one plain `DO_NOT_TRACK=1 graft ask "<question>"` (it copies the main checkout's graph), then re-check; on the main checkout, run `DO_NOT_TRACK=1 graft build`.

**Graphify** (`graphify-out/`) maps calls, imports and references. For "what calls this / what will my change touch?" use `graphify affected "<symbol>"`, `graphify path "A" "B"` and `graphify explain "<symbol>"`; `graphify query "<question>"` searches the graph. Refresh it with `graphify update .`.

`graphify query` and `graft ask` match words, not meaning, so use the identifiers you expect. Read the source at the positions they return; source, tests and CI stay authoritative.

Never run `graft init`, `graft build --deep` or `graft mcp` / MCP hooks, and never install Graft with `--ignore-scripts`. Never commit `graft/`, `graphify-out/` or `.ignore`. Full guide: Julianb233/juliboop `docs/graft-cli.md`.
