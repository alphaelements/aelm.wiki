> [!NOTE]
> [日本語版はこちら](ja-Editor-Viewport)

# Editor Viewport

## 1. Overview

The schematic canvas supports pan, zoom, and grid display. These controls let you navigate large circuit diagrams efficiently, focusing on the area you need while maintaining awareness of the overall layout.

## 2. Pan (Scroll)

Pan moves the visible area of the canvas without changing the zoom level.

| Input | Action |
|-------|--------|
| **Middle mouse button + drag** | Pan the canvas |
| **Shift + Left mouse button + drag** | Alternative pan (for laptops without a middle mouse button) |

The cursor changes to a grabbing hand during pan operations, providing visual feedback that you are in pan mode.

## 3. Zoom

Zoom changes the magnification level of the canvas.

| Input | Action |
|-------|--------|
| **Mouse wheel up** | Zoom in (x1.1 per step) |
| **Mouse wheel down** | Zoom out (÷1.1 per step) |

Key behaviors:

- **Cursor-centered zoom** -- The zoom is anchored at the cursor position. Scrolling up zooms toward the cursor; scrolling down zooms away from it. This makes it easy to zoom into a specific part of the circuit.
- **Zoom range** -- The zoom level is clamped between **0.1** and **200** pixels/mm. This prevents zooming out so far that the circuit becomes invisible, or zooming in so far that individual pixels dominate the view.

## 4. Grid Display

The grid provides a visual reference for component placement and alignment.

| Property | Default |
|----------|---------|
| **Visibility** | Visible |
| **Pitch** | 2.54 mm (100 mil) |
| **Grid line color** | Light gray (`#DCDCDC`) |
| **Subdivision color** | Very light gray (`#F0F0F0`) |

Grid behavior:

- The grid is drawn behind all circuit elements.
- Grid visibility and pitch are configurable via `.aproj` (project config) and `.astyle` (style) files.
- Toggle grid visibility with the `aelm.toggleGrid` command.

## 5. Zoom Commands

| Command | Default keybinding | Description |
|---------|-------------------|-------------|
| `aelm.zoomToFit` | `Ctrl+0` (`Cmd+0` on macOS) | Centre the canvas on the circuit and scale it to fit with a 10% margin. Honours every visible artefact — components, routed wires, notes, figures, and plots — so off-canvas annotations are pulled into view. Works the same for `circuit`, `block_diagram`, and `flow_chart` modules. Also available from the command palette (`AELM: Zoom to Fit`), the screen-full button in the editor title bar, and the floating overlay button at the top-right of the canvas. |
| `aelm.resetZoom` | `Ctrl+Shift+0` (`Cmd+Shift+0` on macOS) | Restore the viewport to centre `(0, 0)` at the default zoom of 15 px/mm — the same state a freshly-opened editor uses. Also available from the command palette (`AELM: Reset Zoom`), the zoom-out button in the editor title bar, and the floating overlay button next to Zoom to Fit. |

## 6. Coordinate System

AELM uses three coordinate systems internally:

| System | Unit | Description |
|--------|------|-------------|
| **Grid coordinates** | Integer (`grid_x`, `grid_y`) | 1 unit = 2.54 mm. Used for component placement in the DSL. All components snap to grid positions. |
| **World coordinates** | mm | Absolute position in millimeters. Used for precise layout calculations and rendering. |
| **Canvas coordinates** | Pixels | Screen pixel positions. Used for mouse interaction and display. Depends on the current zoom level and pan offset. |

The coordinate transforms between these systems are:

```
Grid → World:    world_x = grid_x × 2.54
World → Canvas:  canvas_x = (world_x - pan_x) × zoom
```

---

See also:

- [Editor Overview](Editor-Overview) -- View modes, file associations, and export
- [DSL Placement Hints](DSL-Placement-Hints) -- Controlling component positions in code
- [Style Reference](Style-Reference) -- Customizing grid and visual appearance
