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

## Inline math (`$...$`)

`$expr$` fences inside note text route through a vendored KaTeX-grade typesetter. The fragment is laid out with stacked numerators, growing radicals, large-operator limits, matrices, and accents — and the surrounding sticky-note card automatically grows both horizontally **and vertically** to enclose the rendered glyphs.

```
notes {
    N_DIV: note "$V_{out} = V_{in} \cdot \frac{R_2}{R_1 + R_2}$"
        place: (0, 0)  style { font_size: 1.8; }

    N_FILTER: note "$f_c = \frac{1}{2\pi RC}$"
        place: (0, -6) style { font_size: 1.8; }

    N_MIXED: note "Stored: $E = \frac{1}{2} CV^2$"
        place: (0, -12) style { font_size: 1.8; }
}
```

Multi-line bracket blocks may carry math on every line; the per-line height grows independently so a tall fragment never crashes into the line above or below.

### Coverage

The math layer accepts the KaTeX command set, including the constructs that show up most often in EDA / physics / control documentation:

| Category | Examples |
|---|---|
| Algebra | `\frac{a}{b}`, `\sqrt{...}`, `^`, `_`, `\pm`, `\cdot`, `\binom{n}{k}` |
| Calculus | `\frac{d}{dx}`, `\frac{\partial^2 u}{\partial t^2}`, `\nabla`, `\dot{x}`, `\ddot{x}` |
| Integrals | `\int_a^b`, `\oint_C`, `\iint_S`, `\iiint_V` |
| Series / limits | `\sum_{k=0}^{N-1}`, `\prod_{i=1}^n`, `\lim_{x \to 0}`, `\infty` |
| Linear algebra | `\begin{pmatrix} ... \end{pmatrix}`, `bmatrix`, `vmatrix` (determinant), `\det` |
| Piecewise / aligned | `\begin{cases} ... \end{cases}`, `\begin{aligned} ... \end{aligned}` |
| Greek (lc/UC) | `\alpha \beta \gamma ... \omega`, `\Gamma \Delta ... \Omega` |
| Vectors / accents | `\vec{v}`, `\hat{x}`, `\bar{x}`, `\widehat{ABC}`, `\widetilde{ABC}` |
| Relations | `=`, `\approx`, `\propto`, `\leq`, `\geq`, `\neq`, `\equiv`, `\cong` |
| Set / logic | `\in`, `\subseteq`, `\cup`, `\cap`, `\setminus`, `\forall`, `\exists`, `\implies` |
| Number sets | `\mathbb{R}`, `\mathbb{Z}`, `\mathbb{N}`, `\mathcal{L}` |
| Delimiters | `\langle`, `\rangle`, `\left| ... \right|`, growing `\left( ... \right)` |
| Text-in-math | `\text{if } n \in \mathbb{N}` |

`examples/math-showcase.aelm` exercises every category above.

### Authoring rules

- aelm string literals do **not** process backslash escapes, so LaTeX commands are written with a single `\` directly: `"$\frac{1}{2}$"`, not `"$\\frac{1}{2}$"`.
- `$` is the math fence — it does not need escaping inside the formula. A trailing unmatched `$` is treated as plain text.
- Parse failures fall back to the literal `$expr$` text so authors can see exactly what was rejected without losing the surrounding note.
- The fragment colour, weight, and font size cascade from the note's resolved style — `style { fill: "#1860a0"; font_size: 2.0; }` themes the math glyphs the same way it themes the surrounding text.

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
