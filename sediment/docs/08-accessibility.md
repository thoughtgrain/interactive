# 08 · Accessibility

Sediment is a tool for understanding information, so if a person using assistive tech can't reach that understanding, the product has failed at its core job. That's why accessibility shows up as a constraint in the architecture (the ViewSpec has no style fields, and every chart has a table twin), not as a checklist at the end.

My baseline is **WCAG 2.2 AA** applied to a native app, plus Apple's accessibility APIs used properly: VoiceOver, Full Keyboard Access, Voice Control, Dynamic Type, Reduce Motion, Increase Contrast, and Differentiate Without Color.

## The layer panel

The layer panel is the most custom control in the app, so it gets the most attention.

- **Structure.** It's a SwiftUI `List` with `.accessibilityElement(children: .contain)` rows. Each row reads as: *title, operation kind, status, visible or hidden, frozen or not*. For example: "1906 quake: insurers, search layer, complete, visible, frozen."
- **Actions, not just buttons.** Every row exposes custom actions (`.accessibilityAction(named:)`): *Hide*, *Peek*, *Freeze*, *Build view*, *Show inputs*, *Show dependents*, and *Move up/down*. So VoiceOver and Voice Control users get the full model without having to hunt for tiny eye icons.
- **Consequences are announced.** When hiding a layer would branch and reprocess (see [03 · Layer model](03-layer-model.md#two-different-ways-to-turn-off-a-layer)), the confirmation is a real dialog with focus moved into it, not a toast. After it completes, an announcement says: "Created branch 'main – without 1906 quake: insurers'. 3 layers need processing."
- **Keyboard.** ↑/↓ moves between layers, Space toggles visibility, ⌥Space peeks, ⌘F freezes, ⌘⇧V builds a view, and ⌘[ / ⌘] moves between branches. Every one of those is also in the menu bar, so they're discoverable and remappable through System Settings.
- **Dependencies are navigable, not just drawn.** The DAG lines on the canvas are decorative for sighted users. The same information is available through *Show inputs* and *Show dependents*, which move focus along the graph.

## The composite canvas

- Claims are grouped by status (contested first, then corroborated, then uncontested, then superseded), and each group is a heading, so the VoiceOver rotor can jump between them.
- Status is never conveyed by color alone. Contested claims have an icon and the word "Contested." Superseded claims are struck through *and* labeled.
- Evidence is one action away. *Show evidence* opens the source chunk with the cited span selected and focused.

## Generated views

These rules are enforced by the renderer, not left to the model (see [06 · View spec](06-view-spec.md#renderer-rules-swiftui)):

- **Every view has a heading and a summary.** `title` and `summary` are required by the schema.
- **Every chart has a table twin**, plus `AXChartDescriptor`, so Audio Graphs work. The chart's required `description` field becomes its accessibility summary.
- **Every component has a label.** The schema requires `label` on all data components.
- **The model can't choose colors, fonts, or sizes.** That rules out a whole class of contrast and legibility failures by construction.
- **Timelines and maps have list equivalents.** A map pin is also a row in an adjacent list, and a timeline is navigable as an ordered list of events.
- **Dynamic Type everywhere.** Views reflow instead of truncating. `split` collapses to `stack` at large text sizes.

## Drive mode

- The "Sediment is driving" overlay is announced when it appears, and it stays focusable, so a VoiceOver user can always reach **Stop**.
- ⌘. works regardless of focus.
- Because drive steps use the AX tree of the target app, the drive log doubles as a rough accessibility audit of the sites it visited. Unlabeled buttons show up as `AXButton (no label)` in the log. That's a side benefit I want to keep visible, not hide.

## Testing

- **Automated.** XCUITest runs `performAccessibilityAudit()` (Xcode 15+) on every main screen and on a gallery of rendered ViewSpecs. Snapshot tests cover the extremes of Dynamic Type, Increase Contrast, and Reduce Motion.
- **Contract level.** Since the ViewSpec schema requires labels, summaries, and chart descriptions, some accessibility failures get caught in Rust tests on Linux before any UI exists.
- **Manual.** Each milestone gets a VoiceOver-only pass and a keyboard-only pass on its new flows, recorded in the milestone's exit criteria ([09 · Roadmap](09-roadmap.md)).
