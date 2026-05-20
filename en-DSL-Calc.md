# DSL — `calcs {}` Block

Interactive calculation block: editable variable boxes (`var`) and
LaTeX-typeset formula results (`formula`) that re-evaluate when the
author edits a value in the WebView.

## Quick example

```
calcs {
    R: var 10k type: Ohm  place: (-2, -5) label_pos: below
    C: var 100n type: Farad place: (8, -5) label_pos: left

    fc: formula "1 / (2 * pi * R * C)"
        display: "$f_c = {fc}$ Hz"
        place: (18, -5)
}
```

## Variables (`var`)

```
ID: var DEFAULT_VALUE [type: TYPE] [label_pos: POS] [place: COORD] [visible: BOOL] [lock: LEVEL] [style { ... }]
```

| Property | Required | Description |
|---|---|---|
| `DEFAULT_VALUE` | yes | SI-prefixed value (`1k`, `100n`, `4.7M`, `3.3`) |
| `type:` | no | `Ohm \| Farad \| Henry \| Hertz \| Volt \| Ampere \| Watt \| Float` — defaults to dimensionless |
| `label_pos:` | no | `above \| below \| left \| right` — variable name label position; defaults to `above` |
| `place:` | no | absolute / pin-relative placement |
| `visible:` | no | defaults to `true` |
| `lock:` | no | `none \| position \| full` |
| `style { ... }` | no | inline style override |

### `label_pos:`

Controls where the variable name (and optional unit label like `R [Ω]`)
renders relative to the input box.

- `above` (default): centred above the box
- `below`: centred below the box
- `left`: right-aligned to the left of the box
- `right`: left-aligned to the right of the box

The same property can be set through a stylesheet using the `calc_var`
pseudo-element. Inline `label_pos:` on the variable wins over the
stylesheet value; both falling through yield `above`.

## Formulas (`formula`)

```
ID: formula "EXPR" [display: "TEMPLATE"] [place: COORD] [visible: BOOL] [lock: LEVEL] [style { ... }]
```

- `EXPR` references variables (`R`), other formulas (`fc`), and
  instance parameters (`R1.resistance`). Standard math functions:
  `sin`, `cos`, `tan`, `exp`, `log` (base 10), `ln`, `sqrt`, `abs`,
  `pow(a,b)`, `atan2(y,x)`, `max(a,b)`, `min(a,b)`, plus `pi`, `e`.
- `display:` supplies a LaTeX template with `{ID}` interpolation slots.
  Without it, the renderer uses `"ID = {ID}"`.
- `place:` is mandatory in practice — auto-layout for formulas is a
  fallback and may produce overlapping output.

## Calc → Plot integration

Trace expressions in `plots {}` can reference calc identifiers
directly. See [DSL — Plots](en-DSL-Plot.md) — *Calc-driven traces*.

## Inline style block

```
calcs {
    R: var 10k type: Ohm style {
        font_size: 1.8;
        fill: "#222";
        background: "transparent";
        text_align: "left";
        label_pos: "below";
    }
}
```

Supported keys: `font_size`, `fill`, `background`, `text_align`,
`label_pos`. All optional; missing keys cascade through the stylesheet
`calc_var { ... }` selector to the engine defaults.
