> [!NOTE]
> [日本語版はこちら](ja-Editor-Components)

# Editor -- Component Interactions

## 1. Overview

When a schematic is open in the AELM editor, you can interact with placed components directly on the canvas. Click, double-click, drag, and keyboard shortcuts let you inspect, navigate, move, and transform components without leaving the visual editor. Every visual change is automatically synced back to the source files (reverse sync).

## 2. Click (Select)

**Left-click** on a component to select it:

- The component is highlighted on the canvas with a selection outline.
- The text editor navigates to the corresponding instance line in the `.aelm` source (diagram-to-code).
- In side-by-side mode, the code editor scrolls to and highlights the instance declaration with a subtle background color.

Conversely, when the **cursor in the code editor** lands inside an instance declaration line, the canvas highlights that component automatically (code-to-diagram sync).

This bidirectional highlight makes it easy to keep canvas and source in lock-step while you read or edit a schematic.

## 3. Double-Click (Drill Down)

**Double-click** on a module instance to drill down into its sub-module:

- The canvas transitions to show the contents of the sub-module (hierarchical navigation).
- A **breadcrumb trail** appears at the top of the editor, showing the hierarchy path.
- Click any breadcrumb entry to navigate back up the hierarchy.
- Double-click only works on instances whose type is a **module** (not a part). Double-clicking a part instance has no effect.

## 4. Drag (Move)

**Left-click + drag** on a component to move it:

- A **drag threshold** of 3px is applied -- the drag does not commit until the cursor has moved at least 3 pixels from the click origin. This prevents accidental moves.
- During the drag, the component position **snaps to the grid** in 2.54mm increments.
- When the drag completes, the new position is written to the `.astyle` file (reverse sync).
- A **move lock** is held during the drag to prevent concurrent modifications to the same component.
- The move operation is tracked in the **unified undo manager**, so `Ctrl+Z` reverts the position change.

## 5. Keyboard Shortcuts

The following shortcuts apply when a component is hovered or selected:

| Key | Action | Details |
|-----|--------|---------|
| `R` | Rotate +90° | Rotates counter-clockwise. Updates `rot:` in the `.aelm` file. |
| `X` | Mirror horizontal | Flips the component left-right. Updates `mirror:` in the `.aelm` file. |
| `Y` | Mirror vertical | Flips the component top-bottom. Updates `mirror:` in the `.aelm` file. |
| `L` | Toggle lock | Cycles between `unlocked` and `layout_locked`. Updates the `.astyle` file. |
| `Delete` | Delete wire | Deletes the selected wire or connection. |

## 6. Context Menu

**Right-click** on a component to open the context menu:

- **Rotate +90°** -- Same as pressing `R`.
- **Mirror horizontal** -- Same as pressing `X`.
- **Mirror vertical** -- Same as pressing `Y`.
- **Change lock level** -- Opens a submenu to choose any of the 5 lock levels (see below).

## 7. Lock Levels

Components support 5 lock levels that control what can be modified:

| Level | Description |
|-------|-------------|
| `unlocked` | Everything is modifiable -- position, rotation, wiring. |
| `group_locked` | Grouped components move together as a unit. |
| `layout_locked` | Position is fixed; wiring is still editable. |
| `route_locked` | Position and routing are both fixed. |
| `full_locked` | Nothing is modifiable -- the component is completely frozen. |

Lock levels are stored in the `.astyle` file and can be changed via the `L` key (toggles between `unlocked` and `layout_locked`) or the context menu (all 5 levels available).

## 8. Net-tap label drag (v0.4.2+)

Net taps (`<id>: net <NetName>` instances) expose **two** independent interactive handles on the canvas:

1. **Flag glyph** — the connection point. Behaves like any other component: drag moves the tap (and its wire endpoint), `R` rotates it, `L` locks it.
2. **Label text** — the rendered net name (e.g. `GND`, `VCC`, `SDA`). A separate draggable handle so you can nudge the label without moving the wire.

When you drag the label:

- The drag **snaps to half-pitch** (0.5 grid units = 1.27mm) so labels can sit between wire grid lines.
- The delta is written back into the tap body as `label_offset: (dx, dy)`, accumulated on top of any existing offset.
- The handle's bbox is sized from the label text, so longer net names get larger drag targets automatically.

When you press **R** with the label selected, the rotation is forwarded to the underlying tap — the flag and label rotate together. The text never appears upside-down: at R0 / R180 it renders horizontally, at R90 it rotates -90°, at R270 it rotates +90°.

For `label_only: true` nets, only the label handle exists (there is no flag glyph). The text still picks up the tap's rotation and the `label_offset:` is editable through the same drag gesture.
