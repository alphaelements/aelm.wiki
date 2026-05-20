# CLI Apply Commands

> **[Japanese version / 日本語版](ja-CLI-Apply-Commands.md)**

## Overview

Apply commands modify `.aelm` files programmatically. These are primarily debug tools used internally by the editor's reverse sync engine, but can be useful for scripting and automation. These commands never touch `.astyle`.

By default all apply commands modify files in-place. Use with version control.

### Preview & structured output (`--dry-run` / `--json`)

Every apply command accepts two global flags for non-destructive, machine-readable use:

| Flag | Effect |
|------|--------|
| `--dry-run` | Write the modified source to **stdout** and leave the file untouched. Ideal for previewing an edit before committing it. |
| `--json` | Emit a `{ success, data, diagnostics }` envelope to stdout (and do **not** write the file). `data.source` is the full modified source; `data.changes` is a per-line diff array of `{ line, old, new }`. |

```jsonc
// aelm apply-move circuit.aelm R1 12.7 20.32 --json
{
  "success": true,
  "data": {
    "source": "...full modified .aelm source...",
    "changes": [
      { "line": 3, "old": "        R1: Resistor", "new": "        R1: Resistor place: (5, 8)" }
    ]
  },
  "diagnostics": []
}
```

Without either flag, the legacy in-place write behavior is unchanged.

## Commands

### `apply-move`

Move a component to a new position.

```bash
aelm apply-move input.aelm instance_name x y
```

| Argument | Description |
|----------|-------------|
| `input.aelm` | Input `.aelm` file (required) |
| `instance_name` | Name of the component instance (e.g., `R1`) |
| `x` | X coordinate in mm (auto-snapped to 2.54mm grid) |
| `y` | Y coordinate in mm (auto-snapped to 2.54mm grid) |

Modifies the `place:` inline hint in the `.aelm` file. When the instance has no `place:` hint, a new one is inserted; otherwise the existing value is updated. Coordinates are automatically snapped to the 2.54mm grid. The co-located `.astyle` file is never modified.

### `apply-lock`

Change the lock level of a component.

```bash
aelm apply-lock input.aelm instance_name level
```

| Argument | Description |
|----------|-------------|
| `instance_name` | Name of the component instance |
| `level` | Lock level (see below) |

Lock levels:

| Level | Description |
|-------|-------------|
| `unlocked` | Fully editable |
| `group_locked` | Cannot be ungrouped |
| `layout_locked` | Position is locked |
| `route_locked` | Position and routing are locked |
| `full_locked` | Fully locked (no modifications) |

Modifies the `lock:` inline hint in the `.aelm` file. `unlocked` removes the hint instead of writing a redundant annotation. The co-located `.astyle` file is never modified.

### `apply-rotate`

Rotate a component.

```bash
aelm apply-rotate input.aelm instance_name degrees
```

| Argument | Description |
|----------|-------------|
| `instance_name` | Name of the component instance |
| `degrees` | Rotation angle: `0`, `90`, `180`, or `270` |

Modifies the `rot:` hint in the `.aelm` file.

### `apply-mirror`

Mirror a component.

```bash
aelm apply-mirror input.aelm instance_name axis
```

| Argument | Description |
|----------|-------------|
| `instance_name` | Name of the component instance |
| `axis` | Mirror axis: `horizontal` or `vertical` |

Modifies the `mirror:` hint in the `.aelm` file.

### `apply-wire-reconnect`

Reconnect a wire from one pin to another.

```bash
aelm apply-wire-reconnect input.aelm old_pin new_pin
```

| Argument | Description |
|----------|-------------|
| `old_pin` | Current pin reference in `instance.pin` format (e.g., `R1.p1`) |
| `new_pin` | New pin reference in `instance.pin` format (e.g., `R1.p2`) |

Replaces the `old_pin` reference with `new_pin` in the connections block.

### `apply-add-connection`

Add a new wire connection.

```bash
aelm apply-add-connection input.aelm from_pin to_pin
```

| Argument | Description |
|----------|-------------|
| `from_pin` | Source pin in `instance.pin` format (e.g., `R1.p2`) |
| `to_pin` | Destination pin in `instance.pin` format (e.g., `Q1.b`) |

Rejects duplicates (including reverse direction). Creates the `connections` block if it does not exist.

### `apply-update-waypoints`

Update routing waypoints for a connection.

```bash
aelm apply-update-waypoints input.aelm from_pin to_pin "waypoints"
```

| Argument | Description |
|----------|-------------|
| `from_pin` | Source pin in `instance.pin` format |
| `to_pin` | Destination pin in `instance.pin` format |
| `waypoints` | Waypoint coordinates in `(x,y),(x2,y2)` format, or empty string `""` to clear |

### `apply-delete-connection`

Delete a wire connection.

```bash
aelm apply-delete-connection input.aelm from_pin to_pin
```

| Argument | Description |
|----------|-------------|
| `from_pin` | Source pin in `instance.pin` format |
| `to_pin` | Destination pin in `instance.pin` format |

### `apply-toggle-note-visibility`

Toggle a block-form note's `visible:` hint. The renderer keeps emitting a memo placeholder marker for hidden notes so the canvas can still hit-test the hidden node and surface a "show" affordance.

```bash
aelm apply-toggle-note-visibility input.aelm note_id true|false
```

| Argument | Description |
|----------|-------------|
| `note_id` | The `<id>` in `<id>: note "..."` (block form only). |
| `visible` | `true` (drop `visible: false`) or `false` (write `visible: false`). |

## Usage Examples

```bash
# Move R1 to grid position (5, 8) — input as mm
aelm apply-move circuit.aelm R1 12.7 20.32

# Rotate Q1 by 90 degrees
aelm apply-rotate circuit.aelm Q1 90

# Mirror U1 horizontally
aelm apply-mirror circuit.aelm U1 horizontal

# Lock C1 position
aelm apply-lock circuit.aelm C1 layout_locked

# Add connection from R1.p2 to Q1.b
aelm apply-add-connection circuit.aelm R1.p2 Q1.b

# Reconnect wire from R1.p1 to R2.p1
aelm apply-wire-reconnect circuit.aelm R1.p1 R2.p1

# Set waypoints for a connection
aelm apply-update-waypoints circuit.aelm R1.p2 Q1.b "(25.4,12.7),(25.4,20.32)"

# Clear waypoints
aelm apply-update-waypoints circuit.aelm R1.p2 Q1.b ""

# Delete connection
aelm apply-delete-connection circuit.aelm R1.p2 Q1.b

# Preview a move without writing the file (modified source to stdout)
aelm apply-move circuit.aelm R1 12.7 20.32 --dry-run

# Get the edit as structured source + per-line diff
aelm apply-move circuit.aelm R1 12.7 20.32 --json
```

## Notes

- By default all apply commands modify files **in-place**; use `--dry-run` or `--json` for a non-destructive preview. Always use version control to track changes.
- These commands are primarily for debugging and testing the reverse sync engine.
- Coordinates use millimeters and are automatically snapped to the 2.54mm grid.
- Pin references use the `instance.pin` format (e.g., `R1.p1`, `Q1.b`, `U1.vcc`).

## See Also

- [CLI Reference](CLI-Reference.md) — Core CLI commands (export, check, format)
- [DSL Connections](DSL-Connections.md) — Connection syntax in `.aelm` files
- [DSL Placement Hints](DSL-Placement-Hints.md) — Placement hint syntax (`rot:`, `mirror:`)
