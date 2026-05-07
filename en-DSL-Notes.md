# DSL Notes

> :book: [日本語版はこちら](ja-DSL-Notes)

`notes` are textual annotations that ride alongside the schematic without affecting electrical behaviour. DRC and routing ignore them. Use notes for titles, value callouts, design-intent reminders, and side captions. This page covers all three note forms, the per-note style block, the in-canvas interactions, and the multi-line authoring rule.

## Three forms

| Form | Where it lives | Position | Multi-line |
|---|---|---|---|
| Block-form (Standalone) | `notes { N1: note "..." place: (x, y) }` | Author-specified `place:` | Yes |
| Inline on instance | `R1: Resistor ... note: "..."` | Auto: above the reference designator | No |
| Inline on connection | `R1.p2 -> R2.p1 note: "..."` | Auto: routing midpoint | No |

The block form is the only form that accepts `place:`, multi-line bodies, and a `style { ... }` block. Inline forms are short, position-derived labels.

## Block-form (`notes { }`)

Every block-form note declares an `id`, a body, and an optional set of hints:

```
notes {
    N_TITLE: note "Voltage Divider Demo"
        place: (3, -6)
        style { font_size: 2.0; font_weight: bold; }

    N_R1: note "10k pull-up"
        place: R1.p1(0, -3)
}
```

The `notes { }` block must live inside a `module { }`. Authors cannot place a `notes` block at the top level of a `.aelm` file.

### Hints

| Hint | Effect |
|---|---|
| `place: (x, y)` | Absolute placement in grid units |
| `place: Inst.pin(dx, dy)` | Pin-relative placement (offset from a pin's world position) |
| `place: Inst(dx, dy)` | Component-relative placement (offset from a component's body origin) |
| `rot: 0 / 90 / 180 / 270` | Rotation about the placement anchor (clockwise) |
| `lock: <level>` | Pin the note in place (`unlocked` / `group_locked` / `layout_locked` / `route_locked` / `full_locked`) |
| `visible: true / false` | `false` hides the text but keeps a small marker so the editor can still surface the note |
| `style { ... }` | Per-note inline style — see [Style Reference](en-Style-Reference#note-inline-style-per-note) |

The card centres on the placement anchor by default — `place: (0, 0)` lands the note's centre at world `(0, 0)`. `text_align` (style) controls per-line alignment within the card.

## Multi-line bodies — raw bracket block

When a note needs more than one line, use the raw bracket block:

```
notes {
    N_MEMO: note [
        keep notes readable
        without crowding
        each line is one row
    ]
        place: (0, 0)
}
```

Inside `[ ... ]`:

- Each source line becomes one rendered row
- No per-line quotes, no comma separators
- Per-line whitespace is trimmed, so the bracket block can be indented inside the parent `notes { }` body without the indent leaking into the rendered text
- Leading / trailing blank lines are dropped
- A literal `]` in the body can be escaped as `\]`

Embedded newlines inside a single `"..."` are rejected at the grammar layer — multi-line authoring goes through the bracket block.

## Inline forms

```
instances {
    R1: Resistor(value: 10k) place: (0, 0) note: "pull-up"
}
connections {
    R1.p2 -> R2.p1 note: "midpoint"
}
```

Inline notes are short, single-line labels. They auto-position above the reference designator (instance form) or at the routed wire's midpoint (connection form). They do not accept `place:`, `rot:`, `lock:`, or `style { }` — those only make sense on a positioned card.

A literal newline inside an inline `note: "..."` body is rejected (use the block form for multi-line content).

## Visibility

`visible: false` keeps the note in the IR but suppresses the text glyph emission. The renderer draws a small grey memo placeholder at the anchor so editors can surface "there's a hidden note here" without re-parsing the file. This pairs with the `V` key (and the right-click `Toggle Visibility` menu entry) in the WebView.

## In-canvas interactions

Block-form notes participate in the same gesture set as symbols:

| Key / gesture | Effect on the selected note |
|---|---|
| Drag | Move (write-back to `place:`) — blocked when `lock:` is non-`unlocked` |
| `R` | Rotate +90° (writes `rot:`) |
| `L` | Toggle lock between `unlocked` and `layout_locked` |
| `Del` / `Backspace` | Delete the entire `<id>: note ...` block (continuation lines included) |
| `V` | Toggle `visible:` |
| Right-click | Menu with Rotate / Visibility / Lock Level / Delete |

Inline-form notes do not surface these gestures — they are anchored to the parent instance / connection and follow it.

## Style cascade

For block-form notes, the resolved style comes from this chain (highest priority first):

1. Per-note inline `style { ... }` block
2. Stylesheet `note { ... }` rule (`.astyle`)
3. Engine defaults (`font_size: 1.27mm`, dark grey text)

See the [Style Reference — note inline style](en-Style-Reference#note-inline-style-per-note) for the full property list.
