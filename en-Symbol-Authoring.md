> 📖 [日本語版はこちら](ja-Symbol-Authoring)

# Custom Symbol Authoring

AELM ships with 35+ built-in symbol templates covering the common schematic shapes. When you need a shape that isn't built in — a vendor-specific logo, a unique relay body, a stylised buzzer — you can declare it inline with a `symbol {}` block in any `.alib` or `.aelm` file. The geometry you author is validated at parse time and then rendered through the same pipeline as the built-ins.

> See the design spec [`BD-Symbol-Authoring`](https://gitlab.home:8888/apro/eda/aelm/-/blob/main/wiki/Specification/BD-Symbol-Authoring.md) for the full formal grammar and validation rule set.

---

## §1 Quick Example

```aelm
symbol MyZigResistor {
    pins {
        p1: (-0.5, 0) direction: left  pin_length: 0.5
        p2: ( 0.5, 0) direction: right pin_length: 0.5
    }
    draw {
        line (-0.5, 0) -> (0.5, 0)
        polyline (-0.5, 0) (-0.3, 0.2) (-0.1, -0.2) (0.1, 0.2) (0.3, -0.2) (0.5, 0)
    }
    label_anchor: (0, -0.8) anchor: center
}

part CustomResistor {
    params { value: Ohm = 10k }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: MyZigResistor
}
```

`CustomResistor` now renders with your zig-zag body anywhere it is instantiated.

---

## §2 Block Layout

A `symbol {}` block has three sections, in this order:

```
symbol <Name> {
    pins { ... }        // required
    draw { ... }        // required
    label_anchor: ...   // optional
}
```

- `<Name>` is `PascalCase` or `snake_case`. It must not clash with a built-in template (the parser rejects `symbol resistor {...}` with `E_SYM_007`).
- `pins` lists at least one pin.
- `draw` lists at least one primitive.
- `label_anchor` overrides where the reference designator (`R1`, `U1`, …) is drawn.

Symbols are top-level declarations; they can sit alongside `use`, `part`, and `module` in any file.

---

## §3 Pin Declarations

```
<pin_name> : ( <x>, <y> ) direction: <left|right|up|down> [pin_length: <n>] [show_label: <bool>]
```

- **Position** — coordinates of the pin where it meets the symbol body.
- **Direction** — which way the pin stub points *away* from the body (the outward convention used by every built-in). A pin on the left side of the body has `direction: left`.
- **`pin_length`** — length of the stub, in grid units. Defaults to 1.0.
- **`show_label`** — draw the pin name next to the stub. Defaults to `true`.

The wire-connection point is `position + direction × pin_length`. That endpoint **must land on an integer grid node**; AELM rejects anything else with `E_SYM_003`.

The built-ins place body-edge pins at half-grid coordinates and use `pin_length: 0.5` to reach the grid — you can follow the same pattern.

---

## §4 Draw Primitives

Seven shapes map 1-to-1 with the internal `DrawCommand` enum.

### `line`
```
line ( x1, y1 ) -> ( x2, y2 )
```

### `rect`
```
rect ( x, y ) width <w> height <h>
rect ( x, y ) width <w> height <h> stroke_width <sw>
```

### `circle`
```
circle center ( x, y ) radius <r>
circle center ( x, y ) radius <r> filled
```

### `arc`
```
arc center ( x, y ) radius <r> start <deg> sweep <deg>
```
- `start` is measured from the +X axis, increasing counter-clockwise.
- `sweep` is positive counter-clockwise, negative clockwise.

### `polyline`
```
polyline ( x1, y1 ) ( x2, y2 ) ...
```

### `filled_polygon`
```
filled_polygon ( x1, y1 ) ( x2, y2 ) ( x3, y3 ) ...
```
Requires at least three points.

### `text`
```
text "literal content" at ( x, y ) size <s> anchor <left|center|right>
```
Content must be a plain string literal — no expressions, no variables.

Coordinates can be integers or decimals. Numbers may be negative.

---

## §5 Label Anchor

Reference designators follow the symbol via `label_anchor`:

```
label_anchor: ( 0, -0.8 ) anchor: center
```

- `position` is in local grid units.
- `anchor` controls horizontal alignment (`left` / `center` / `right`).

When omitted, the renderer picks a default position just outside the bounding box.

---

## §6 Validation Rules

All rules are enforced at parse time; errors drop the symbol, warnings keep it.

| Code | Severity | Rule |
|------|----------|------|
| `E_SYM_002` | Error | Two pins share the same position within a symbol |
| `E_SYM_003` | Error | Pin stub endpoint (`position + direction × pin_length`) is not on an integer grid |
| `E_SYM_004` | Error | Duplicate pin name within a symbol |
| `E_SYM_005` | Error | `draw {}` block is empty |
| `E_SYM_006` | Error | `pins {}` block is empty |
| `E_SYM_007` | Error | Symbol name collides with a built-in template |
| `E_SYM_008` | Error | Two custom symbols share the same name in one file |
| `W_SYM_001` | Warning | A pin lies outside the bounding box of the draw commands |
| `W_SYM_002` | Warning | The symbol has only one draw command (likely too sparse) |

The fixes are usually local: shift the stub by adjusting `pin_length`, rename the clashing symbol, or add another `draw` command to cover the pin.

---

## §7 Packaging a Library

A shareable library is a folder of `.alib` files plus a license. Each `.alib`
starts with a `library {}` metadata header so AELM can enforce semver on the
consumer side (#134-P3):

```
my-aelm-library/
├── README.md
├── LICENSE                     (MIT / Apache-2.0 recommended)
├── parts/
│   ├── symbols.alib            # symbol {} declarations + library {} header
│   └── parts.alib              # part {} bindings that use the symbols
└── examples/
    └── demo.aelm               # something a consumer can render
```

Consumers point the `.aproj` at your library directory (see
[DSL Project Config](en-DSL-Project-Config)) and then `use "symbols.alib"` as
usual. Run `aelm lib validate ./parts` before publishing to surface missing
metadata, off-grid pins, and duplicate names
(see [CLI Reference](en-CLI-Reference.md#lib-validate-134-p3)).
`aelm lib compile vendor.svg --to-json` converts artwork from a vector editor
when authoring symbols visually.

Full packaging recipe (naming, LICENSE / README templates, GitHub publishing,
consumption patterns): see the
[Library Publishing Guide](en-Library-Publishing-Guide.md).

An in-repo example lives under
[`examples/custom-symbols-smoke/`](https://gitlab.home:8888/apro/eda/aelm/-/tree/main/examples/custom-symbols-smoke) —
it re-implements ten common parts using only the Option-A DSL.

---

## §8 Tips

- Draw the body **including** the stub attach points (`line (-0.5, 0) -> (0.5, 0)` on two-terminal shapes). That both documents the intent and suppresses `W_SYM_001`.
- Keep `pin_length >= 0.5`. A zero-length stub routes wires through the body and looks like a short in the rendered SVG.
- `text` inside a symbol renders as non-interactive static text. Use it for inside labels like `+` / `−` on op-amps.
- Hot-reload of library `.alib` edits lands in `#134-P3`: the LSP re-publishes
  diagnostics when a watched `.aproj` or `.alib` changes, so library edits
  propagate on save without restarting the editor.

---

Last updated: 2026-04-18
