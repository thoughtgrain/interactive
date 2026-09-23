# 03 · Layer model

This is the heart of Sediment. Everything else (capabilities, the model, the UI) exists to produce, combine, and display layers. If this document is wrong, the app is wrong. So I'm being precise here and leaving the other docs looser.

## Vocabulary

| Term | Meaning |
|---|---|
| **Session** | One research file (`.sediment` bundle). It holds every layer, branch, and blob for one investigation. |
| **Operation** | A description of a unit of work: its kind, parameters, and which layers it reads from. |
| **Layer** | The recorded *result* of running one operation. After completion it's immutable. |
| **Finding** | An item inside a layer: a source, chunk, claim, entity, relation, note, or capture. |
| **Branch** | A named, ordered stack of layer references, each with its own visibility flag. Branches work like git refs. |
| **Composite** | The merged view of all visible layers in a branch. This is what the canvas shows. |
| **Frozen layer** | A layer pinned against recompute, with a sealed content hash. It can carry generated views. |

## Layers

### What a layer holds

```
Layer
├─ id              ULID (sortable by creation time)
├─ op              Operation { kind, params, inputs: [LayerId], model: ModelRef? }
├─ op_key          blake3(kind ‖ canonical(params) ‖ input content hashes ‖ model ref ‖ seed)
├─ status          pending | running | complete | stale | failed
├─ findings        [Finding]
├─ content_hash    blake3 of canonical findings (set on completion)
├─ frozen          bool (+ frozen_at, views: [ViewSpecId])
├─ egress          [RequestRecord]  every network touch this op made
└─ meta            title, created_at, origin_branch, error?
```

The formal shape lives in [`schemas/layer.schema.json`](../schemas/layer.schema.json).

### Operation kinds

| Kind | Reads from | Produces |
|---|---|---|
| `search` | visible layers (context) | a plan, sources, chunks, claims |
| `fetch` | nothing (a URL) | a source, chunks |
| `capture` | nothing (screen region) | a capture image, OCR text, a VLM description, claims |
| `drive` | visible layers (goal context) | an action log, captured pages or screens, claims |
| `note` | nothing | my own note, which may include claims I assert myself |
| `synthesize` | chosen layers | a summary, relations, derived claims |
| `transform` | one layer | a reshaped copy (filter, dedupe, re-extract) |
| `build_view` | one frozen layer | a ViewSpec (attached to the frozen layer, not a new layer) |

### Findings

Claims are the unit that matters most:

```
Claim
├─ id            stable within its layer
├─ text          "The 1906 fire caused ~$235M in insured losses."
├─ key           canonical assertion key (see "Compositing")
├─ evidence      [ChunkRef { blob_hash, span }]   ← at least one, or it's rejected
├─ confidence    model-reported, 0–1, shown but never used to hide things
└─ stance        add | annotates(ClaimRef) | supersedes(ClaimRef) | contests(ClaimRef)
```

A claim without evidence is a validation failure, and the layer won't complete with one. The only exception is `note` layers, where the evidence is *me*, and the UI labels those claims that way.

## Stacks and compositing

A branch's stack is ordered bottom to top, like Photoshop. The composite is computed by walking the visible layers in order and folding their claims into a claim table keyed by `key`:

- **`add`**: puts the claim in the table. If the key already exists with compatible text, it joins as *corroborating* evidence.
- **`annotates(x)`**: attaches context to claim `x` without changing its status.
- **`supersedes(x)`**: marks `x` as superseded. `x` stays visible (struck through) with a link to what replaced it.
- **`contests(x)`**: marks both claims as **contested**. The composite never picks a winner for me.

These are the blend modes. The resulting claim statuses are `uncontested`, `corroborated(n)`, `contested`, and `superseded`.

### Where claim keys come from

Two layers talking about the same fact rarely use the same words. When a layer completes, the core embeds each claim and looks up the nearest existing claims in the session. Above a similarity threshold, the model gets a tight yes/no question ("do these assert the same thing?"). A yes reuses the existing key, and a no mints a new one. If the model says two claims share a subject but disagree, that becomes a `contests` stance automatically. This is the most model-dependent part of the engine, so every key merge is recorded and can be undone by hand.

## History, visibility, and branches

This is the part I care most about getting right.

### Two different ways to "turn off" a layer

Photoshop has two gestures for this, and so does Sediment:

1. **Hide (click the eye).** The layer's claims leave the composite. If no visible layer above it lists it as an input, that's the end of it. It's a pure view change.

   If later layers *did* depend on it, hiding alone would leave me looking at conclusions whose premises I've just rejected. So in that case the default action is **branch & reprocess**. The layer panel says so before I commit ("3 layers were built on this. Hiding it will reprocess them on a new branch."), and I can choose instead:

2. **Peek (Option-click the eye).** It hides the layer for viewing only, without branching. Dependent layers get a "built on a hidden layer" badge. It's the quick "what does the composite look like without this" gesture, and it never creates or re-runs anything.

### Branch & reprocess, step by step

Given branch `B`, where I hide layer `L`:

1. **Find the blast radius.** `D` = every layer in `B`'s stack that transitively lists `L` as an input, in topological order.
2. **Fork.** Create branch `B′` (auto-named `B – without "L.title"`, and renamable). Its stack is a copy of `B`'s, with `L` hidden. `B′` also records `L` in its **exclusion set**. A layer's *effective* inputs on a branch are always its declared inputs minus that branch's exclusion set.
3. **Re-plan each dependent.** For each `d` in `D`:
   - If `d` is **frozen**, it's carried over unchanged, with a "frozen before `L` was excluded" badge. Frozen means frozen.
   - Otherwise, build `d′.op` from `d.op` using its effective inputs on `B′`, with every remaining input remapped to its `B′` counterpart. Compute `op_key`.
   - If a layer with that `op_key` already exists anywhere in the session, reuse it. That's a **cache hit**, and it's why toggling back and forth is instant.
   - If not, insert `d′` as `stale`.
4. **Recompute lazily.** Stale layers run when I look at them, or all together when I hit **Process branch**. The scheduler runs them in topological order, one model call per role at a time.
5. **Leave `B` untouched.** Nothing in the original branch changes. I can put `B` and `B′` side by side in **Branch compare**, which diffs the two composites claim by claim: added, removed, status changed.

### What reprocessing means for non-deterministic operations

Local models and the live web both produce different results over time, so "re-run" needs rules:

- **Model calls** re-run with the same model ref, temperature 0, and a fixed seed stored in the op. The model ref includes the quantization, so swapping models counts as a different `op_key`, never a silent substitution.
- **Web fetches replay by default.** If `d′` asks for a URL that `d` already fetched, the stored snapshot is reused. Only *new* requests (for example, because the planner came up with different sub-queries without `L`) go to the network, and they still pass through the egress policy. There's a **Refresh sources** action for when I actually want fresh copies, and it's logged as a separate operation.
- **Captures and drives never re-run on their own.** They depend on the state of my screen at the time. Their recorded output is reused, and only the model steps that come after them get recomputed.

### Frozen layers

Freezing a layer:

- seals its `content_hash`. Any future read verifies it.
- excludes it from recompute in every branch, forever.
- makes it eligible for `build_view`, so it can carry one or more generated views (see [06 · View spec](06-view-spec.md)).
- lets me **copy it into another branch**. Frozen layers are the one safe thing to cherry-pick, because they can't be invalidated by where they land.

There is no "unfreeze." Instead there's **Thaw a copy**, which creates a new, unfrozen `transform` layer derived from the frozen one. That keeps the invariant simple: a frozen layer's content is exactly what it was when I froze it, everywhere, always.

### Groups (later)

Photoshop layer groups map nicely to "everything from this one research sprint." Hiding a group follows the same dependency rule as hiding its members. I'm scoping this out of M1, but the schema reserves a `group_id`.

## Storage

The storage model is an append-only operation log in SQLite, plus a content-addressed blob directory. See [ADR 0004](adr/0004-layer-dag-storage.md) for why.

```sql
CREATE TABLE layer (
  id            TEXT PRIMARY KEY,        -- ULID
  op_kind       TEXT NOT NULL,
  op_params     TEXT NOT NULL,           -- canonical JSON
  op_key        TEXT NOT NULL,           -- blake3 hex
  model_ref     TEXT,
  status        TEXT NOT NULL,
  content_hash  TEXT,
  frozen_at     INTEGER,
  group_id      TEXT,
  title         TEXT NOT NULL,
  created_at    INTEGER NOT NULL,
  origin_branch TEXT NOT NULL
);
CREATE INDEX layer_op_key ON layer(op_key);

CREATE TABLE layer_input (               -- dependency DAG edges
  layer_id TEXT NOT NULL REFERENCES layer(id),
  input_id TEXT NOT NULL REFERENCES layer(id),
  PRIMARY KEY (layer_id, input_id)
);

CREATE TABLE finding (
  layer_id TEXT NOT NULL REFERENCES layer(id),
  id       TEXT NOT NULL,
  kind     TEXT NOT NULL,                -- source|chunk|claim|entity|relation|note|capture
  body     TEXT NOT NULL,                -- canonical JSON
  claim_key TEXT,
  PRIMARY KEY (layer_id, id)
);

CREATE TABLE branch (
  id TEXT PRIMARY KEY, name TEXT NOT NULL, parent_branch TEXT,
  forked_from_layer TEXT, created_at INTEGER NOT NULL
);

CREATE TABLE branch_exclusion (          -- layers excluded from inputs on this branch
  branch_id TEXT NOT NULL REFERENCES branch(id),
  layer_id  TEXT NOT NULL REFERENCES layer(id),
  PRIMARY KEY (branch_id, layer_id)
);

CREATE TABLE stack_entry (               -- a branch's ordered stack
  branch_id TEXT NOT NULL REFERENCES branch(id),
  position  INTEGER NOT NULL,
  layer_id  TEXT NOT NULL REFERENCES layer(id),
  visible   INTEGER NOT NULL,            -- 1 shown, 0 hidden
  peek_hidden INTEGER NOT NULL DEFAULT 0,
  PRIMARY KEY (branch_id, position)
);

CREATE TABLE egress (
  layer_id TEXT NOT NULL REFERENCES layer(id),
  at INTEGER NOT NULL, method TEXT NOT NULL, url TEXT NOT NULL,
  status INTEGER, bytes INTEGER, blob_hash TEXT, decision TEXT NOT NULL
);
```

Blobs (page HTML, extracted text, screenshots, and embeddings shards) live at `blobs/ab/cdef…` keyed by blake3 hash, inside the session bundle. Deleting a branch never deletes a layer that another branch still references. Unreferenced layers and blobs get cleaned up by an explicit **Compact session** action, never automatically.

## Invariants the tests will enforce

These go straight into property tests in M1:

1. A complete layer's `findings` always hash to its `content_hash`.
2. A frozen layer is never rewritten, and it's never scheduled for recompute.
3. Hiding a layer never mutates any layer or stack entry in the *source* branch.
4. For any branch, the dependency DAG restricted to its stack is acyclic, and every input of a visible layer appears lower in the stack.
5. Un-hiding `L` on `B′` removes it from the exclusion set, which restores every dependent's original `op_key`. So the result equals `B`'s composite, resolved entirely from cache hits with zero model calls.
6. Every claim in a non-`note` layer has at least one evidence reference that resolves to a stored blob.
7. The composite is a pure function of (stack, visibility, findings): same inputs, same composite.
