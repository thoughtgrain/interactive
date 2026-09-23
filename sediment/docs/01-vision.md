# 01 · Vision

## What I'm building

Sediment is a Mac app for doing research with a local AI. It can read the web, look at my screen, and drive my computer, but it does all of that for one reason: to gather, organize, and understand information. It isn't a general "do my errands" agent. It's a research instrument.

The name comes from the core idea. Every research step deposits a **layer**. Layers pile up over time the way sediment does, and I can read the history of an investigation by looking at the strata: what I searched, what I read, what I captured off my screen, what the model concluded, and what I concluded.

## The three ideas that make it different

1. **Layers, not chat threads.** Most AI research tools give me a scrolling conversation. After twenty turns I can't tell which conclusion depends on which source. In Sediment every operation produces a layer that records exactly what it read from, and the composite of all visible layers is my current understanding. It's the Photoshop mental model: I can see the stack, reorder it, hide parts of it, and inspect any single layer on its own.

2. **History you can switch off, and branches that come from doing that.** If I hide a historical layer, like a source I've decided isn't trustworthy, Sediment doesn't just hide it. It works out which later layers depended on it and re-processes them *without* it, as a new branch. The original line of research stays intact. So "what would I believe if I'd never read that article?" becomes a button, not a thought experiment.

3. **Frozen layers get their own UI.** When a layer is worth keeping, I freeze it. A frozen layer is an immutable snapshot. I can then ask for a custom view built for that specific data: a timeline for a history question, a comparison grid for a product decision, a map for a place-based question. The view is generated on demand by the local model as a declarative spec and drawn natively. (See [06 · View spec](06-view-spec.md).)

## Principles

- **Local by default, local by design.** Inference, storage, embeddings, and indexing all happen on the Mac. The only network traffic is the fetches I asked for, and each one is recorded against the layer that caused it. There's no telemetry and no cloud model fallback. (See [07 · Privacy & security](07-privacy-security.md).)
- **Provenance is not optional.** Every claim traces back to a layer, and every layer traces back to its inputs and its sources. If Sediment can't say where something came from, it doesn't present it as a finding.
- **Disagreement is surfaced, not smoothed over.** When layers contradict each other, the composite shows the conflict. I'd rather see "these two sources disagree" than get a confident average.
- **The human is the editor.** The model proposes layers. I decide what stays visible, what gets frozen, and what branches survive.
- **Accessible from the first pixel.** The layer panel, the canvas, and every generated view work with VoiceOver and the keyboard, and respect Dynamic Type and Reduce Motion. That's a constraint on the architecture, not a polish pass. (See [08 · Accessibility](08-accessibility.md).)

## Non-goals

These are deliberate. Saying no to them is what keeps the product sharp.

- **Not a general computer-use agent.** Sediment can drive the computer only for research actions: navigate, scroll, select, copy, open. It won't book flights, send email, or fill out forms on my behalf. (See [04 · Capabilities](04-capabilities.md).)
- **Not a chat app.** There's a prompt box, but the output lands in layers, not in a transcript.
- **Not a note-taking app.** Notes exist as one kind of layer, but I'm not trying to replace Obsidian or Notes.
- **Not cross-platform (for now).** It's Mac only, and Apple Silicon only, because the model runtime is MLX. The Rust core is portable by accident of good design, not as a goal.
- **Not a sync service.** There's no account, no server, and no cloud sync. If I want my research on another machine, I export a research file.

## Who it's for

People whose job is to understand something: researchers, designers doing discovery, journalists, analysts, students, and anyone who has ended up with forty browser tabs and a vague feeling they read something important in one of them.
