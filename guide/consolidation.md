# Consolidation into `docs/`

## The ritual

When a work-item ends, or when a pattern recurs across two work-items, promote:
- Specifics stay in `memory/<slug>/`.
- Generalizable patterns move to `docs/<topic>.md` (mutable).

No fixed schedule — triggered by the second occurrence of a class of problem. Don't abstract on the first sighting.

## Why no index file (`MEMORY.md`-style)

The MEMORY.md pattern earns its keep in Claude Code only because it's auto-loaded every session — the index is a cheap preloaded map that saves retrieval cost. In a per-work-item repo, the right `CLAUDE.md` is already auto-loaded when you `cd` in, and `rg` over the rest is sub-100ms. An index would drift; grep never does.

Exception: when a cluster inside `docs/` crosses ~30 files or the user catches themselves grepping the same area repeatedly, add a `docs/<topic>.md` map note. Emergent, not prophylactic (Nick Milo's "mental squeeze point").
