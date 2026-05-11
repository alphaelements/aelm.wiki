> 📖 [日本語版はこちら](ja-Editor-Interactive-Core)

# Editor Interactive Core

The AELM VSCode extension exposes a unified set of canvas gestures that behave identically across every symbol kind — parts, hierarchical modules, `block(...)` primitives, `flow_node(...)` primitives, and bundle-expanded pins.

Under the hood the WebView dispatches gestures against a shared **`InteractiveItem`** contract emitted by the render pipeline. Each item advertises a capability set, and each gesture only runs when the hit target declares the matching capability. This document describes the user-visible behaviour of that dispatch.

## 1. Gesture matrix

| Gesture | Part | Module | `block()` | `flow_node()` | Bundle pin | Note | Plot | Figure |
|---------|------|--------|-----------|---------------|------------|------|------|--------|
| **Drag to reposition** | ✓ | ✓ | ✓ | ✓ | — | ✓ | ✓ | ✓ |
| **Rotate (`R` / menu)** | ✓ | ✓ | ✓ | — | — | ✓ | — | ✓ |
| **Mirror (`M` / menu)** | ✓ | ✓ | — | — | — | — | — | — |
| **Right-click lock menu** | ✓ | ✓ | ✓ | ✓ | — | ✓ | ✓ | ✓ |
| **Delete (`Del` / menu)** | ✓ | ✓ | ✓ | ✓ | — | ✓ | — | ✓ |
| **Double-click drilldown** | multi-unit only | ✓ | when matching `ModuleDef` | — | ✓ (→ bundle) | — | — | — |
| **Code ↔ canvas highlight** | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| **Toggle visibility (`V` / menu)** | — | — | — | — | — | ✓ | — | ✓ |
| **Toggle interactive (menu)** | — | — | — | — | — | — | — | ✓ |

A `—` means the gesture is not offered for that symbol kind. For instance right-clicking a `bundle_pin` does not surface the Lock submenu because locking a single bundle signal is not meaningful — the host module instance owns lock state for the whole group. **Notes** participate as their own kind with the same R / L / Del key shortcuts as symbols: dragging rewrites the `place:` hint, `R` advances `rot:` by 90°, `L` toggles between `unlocked` and `layout_locked`, `Del` removes the entire `<id>: note ...` block, and `V` flips `visible: true` ↔ `visible: false` (hidden notes still emit the memo placeholder marker so the canvas keeps a hit target). **Plots** support drag (rewrites `place:`) and lock (writes `lock:` inside the plot body), but rotation and mirror are intentionally disabled because plot frames are axis-aligned — rotated tick labels would be unreadable. **Figures** (10 primitives: `line`, `figure_rect`, `circle`, `ellipse`, `arc`, `arrow`, `figure_text`, plus `triangle` / `polygon` / `polyline` from #197) support the full gesture set except mirror and drilldown. Dragging shifts `place:`/`from:`/`to:`/`center:` coordinates while leaving `size:` and `radius:` untouched — for `polygon` / `polyline`, dragging the body shifts only the anchor (`points: [...]` entries stay as relative offsets), and each vertex carries its own small drag handle on the canvas that rewrites a single `(x, y)` pair via `apply_figure_vertex_move`. A per-figure `interactive: false` property excludes a figure from hit testing — useful for large background frames that would otherwise block clicks on components underneath. The context menu adds a "Toggle Interactive" entry to flip this property. Inline `style { stroke_dash: "2 1"; stroke_cap: "round"; stroke_join: "bevel"; }` works on every primitive so dashed rects / dotted circles / rounded-cap arcs share one stroke pipeline (#197).

## 2. Gesture details

### 2.1 Drag to reposition

Left-click and drag an item with the **Movable** capability to reposition it. Release writes the new coordinates back into the source file as a `place:` hint (or updates an existing one). Non-movable items (bundle pins, flow edge anchors) ignore the drag.

### 2.2 Rotate

Press `R` after selecting a **Rotatable** item, or use the context menu's "Rotate 90°" entry. Each press advances the rotation by 90° and writes the new `rot:` hint back to the source.

Flow-chart symbols do not rotate. The `flow_node(...)` primitive is orientation-fixed by the spec.

### 2.3 Mirror

Press `M` after selecting a **Mirrorable** item, or use the context menu. Mirror flips the symbol horizontally and is only available for symbols whose geometry benefits from flipping — parts and hierarchical modules. Block-diagram and flow-chart shapes are symmetric, so mirror is intentionally not offered.

### 2.4 Lock

Right-clicking any **Lockable** item opens the lock-level submenu (Unlocked / Group Locked / Layout Locked / Route Locked / Full Locked). Selecting a level writes the `lock:` hint back to the source. Locked items display a padlock overlay on the canvas.

### 2.5 Drilldown

Double-click a **Drillable** item to navigate into its underlying definition:

- A hierarchical module instance drills into the child `module { ... }` declaration.
- A multi-unit part drills into the specific `unit { ... }` block that matches the clicked sub-symbol.
- A `block(...)` primitive drills into the matching `module { ... }` when one exists elsewhere in the project.
- A bundle-expanded pin drills into the `bundle { ... }` definition that declared the signal.

Non-drillable items (simple part instances with a single unit, flow nodes, flow-edge endpoints) do not respond to double-click.

### 2.6 Code ↔ canvas highlight

Every **Highlightable** item participates in bidirectional selection sync:

- Moving the text cursor onto an instance declaration in the editor highlights the corresponding canvas item.
- Clicking or selecting an item on the canvas highlights the originating DSL site in the editor.

## 3. Common situations

**Why does my block diagram ignore `rot: 90` on a flow node?** It's a design choice: flow-chart symbols are orientation-fixed. The parser accepts the token for consistency, but the renderer silently drops it. Use `place:` offsets if you need to steer the layout.

**Why can't I drag a bundle pin?** Bundle-expanded pins are owned by their host module instance — dragging one would be ambiguous (does it move the signal, or drag out a new wire?). To reposition the whole group, drag the host module instance instead. Dragging out a new wire from a bundle pin is a separate gesture (click and hold on the pin tip) that remains available even without `Movable`.

**Why does the retry edge in my flow chart slice through other nodes?** Auto-layout places unhinted primitives in a single row. Back-edges then go diagonally through whatever is between them. Add `place:` hints so the back-target sits in its own column or row. See [DSL-Placement-Hints §9a](DSL-Placement-Hints) for an example.

**How do I restore a figure after "Toggle Interactive"?** Once a figure has `interactive: false`, it no longer responds to click, hover, keyboard shortcuts, or right-click — this is by design, because `interactive: false` removes the figure from the hit-test layer entirely. To restore interactivity, open the `.aelm` source file and delete the `interactive: false` line from that figure's block. The figure will return to the default `interactive: true` state on the next render.

**What is the small diamond marker on hidden figures?** When a figure has `visible: false`, the renderer draws a small diamond-shaped placeholder at the figure's anchor point (similar to the memo icon drawn for hidden notes). This marker gives you a visual hit target so you can click the hidden figure, then press `V` to toggle it back to visible.
