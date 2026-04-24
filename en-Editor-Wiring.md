> [!NOTE]
> [日本語版はこちら](ja-Editor-Wiring)

# Editor -- Wiring

## 1. Overview

The AELM editor lets you create and manage wire connections visually on the schematic canvas. Wires represent electrical connections between component pins. All wiring changes are automatically synced back to the `.aelm` source file (reverse sync).

## 2. Creating Wires

To create a wire, drag from one pin to another:

1. **Click** on a component pin -- the hit test detects pin proximity and highlights the pin.
2. **Drag** toward the target pin -- a preview wire is drawn as you move.
3. **Release** on the target pin to create the connection.

Once released:

- The connection is added to the `connections` block in the `.aelm` file (reverse sync).
- **Duplicate connections** are automatically rejected -- this includes both same-direction and reverse-direction duplicates (e.g., `A.out -> B.in` and `B.in -> A.out` are considered the same connection).

## 3. Wire Routing

Wires follow **Manhattan-style routing** (horizontal and vertical segments only):

- No diagonal wire segments are allowed.
- The automatic router finds paths that **avoid component bodies**, routing around placed parts.
- A **quality scoring** algorithm evaluates whether a direct wire or a net label is a better visual representation. When wires would create excessive crossings or long detours, net labels are preferred.

## 4. Selecting Wires

**Click** on a wire segment to select it:

- The clicked **connection** is highlighted with a bright stroke.
- Other connections in the **same net** are dimmed so the selected connection stands out (per-connection feedback for delete and waypoint operations).
- Connection endpoints are shown with markers to indicate which pins are connected.
- The text editor scrolls to the matching `connections` block line and highlights it with a subtle background color (diagram-to-code).
- Conversely, when the cursor in the code editor lands inside a connection statement, the canvas highlights that wire automatically (code-to-diagram).

## 5. Deleting Wires

To delete wires, select them first, then press `Delete`:

- **Single connection deletion** -- removes one specific connection between two pins.
- **Net deletion** -- removes all connections in the selected net.

Both operations update the `connections` block in the `.aelm` file (reverse sync).

## 6. Waypoint Editing

Wire routing can be adjusted by editing waypoints:

1. **Grab** a bend point on a wire segment.
2. **Drag** to reposition the waypoint -- the new position snaps to the grid (2.54mm increments).
3. **Release** to commit the new routing.

Waypoint positions are stored as `via:` routing hints in the `.aelm` file. This allows you to fine-tune the automatic routing when the default path is not ideal.

## 7. Wire Visual Styles

Wires and related elements use the following default visual styles:

| Element | Color | Size |
|---------|-------|------|
| Standard wire | Dark green (`#006400`) | 0.25mm width |
| Bus | Navy (`#00008B`) | 0.5mm width |
| Junction dot | -- | 0.4mm radius |
| Net label | -- | 1.27mm font size |

- **Junction dots** appear at wire intersections where three or more segments meet, indicating an electrical connection.
- **Net labels** are used to connect distant pins without drawing a long wire.
- All wire visual properties can be customized via `.astyle` pseudo-elements: `wire`, `bus`, and `net_label`.
