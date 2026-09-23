# ADR 0004 · Append-only layer DAG in SQLite + content-addressed blobs

**Status:** Accepted, 2026-09-23

## Context

Layers must be immutable once complete. Branches share layers, recompute needs a cache keyed by operation identity, and frozen layers need tamper-evident content. The storage has to be single-file-ish, portable, and entirely local.

## Options

1. **Mutable document model** (one JSON or CoreData graph per session, rewritten on change). Simple, but branching means deep-copying everything, there's no natural cache, and history is lost on every write.
2. **Git as the storage engine.** It's content-addressed, with real branches. But git models *snapshots of files*, not a dependency DAG between operations. Recompute would still need its own index, and it's heavy to embed.
3. **Append-only SQLite op-log + content-addressed blob directory.** Layers and DAG edges are rows, branches are ordered stack tables pointing at shared layers, and blobs are stored by blake3 hash.

## Decision

Option 3, with the schema in [03 · Layer model](../03-layer-model.md#storage). A session is a `.sediment` bundle directory holding `session.sqlite` and `blobs/`.

## Consequences

- Branching is cheap: it copies stack entries, never layers or blobs.
- `op_key` gives recompute a natural cache, so toggling a layer back on costs nothing.
- `content_hash` on complete layers makes freeze tamper-evident and gives views something stable to pin to.
- Storage only grows. Cleanup is an explicit **Compact session** action that collects layers and blobs no branch references. It never runs automatically, so nothing I might want to compare against disappears behind my back.
- SQLite in WAL mode handles a single writer with UI readers. The core is the only writer.
