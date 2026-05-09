# DSL Plot (Data Plots & Function Traces)

> :book: [日本語版はこちら](ja-DSL-Plot)

Aelm renders data plots directly on the schematic via a `plots {}` block. Plots are pure decoration — DRC and routing skip them entirely. They live alongside `notes {}` and `figures {}` as the fourth annotation primitive (#192 Phase 4.0, available from `0.4.0`).

## Quick example

```
plots {
    P1: plot {
        place: (50, 0)
        size: (60, 25)
        x: { range: 0..0.005, label: "t [ms]", scale: 1000, grid: true }
        y: { range: -1..1, label: "V" }
        traces {
            sin_wave: y = sin(2*pi*1000*x) label: "Vin"
            shifted:  y = 0.5*sin(2*pi*1000*x + 0.785) label: "Vout"
        }
    }
}
```

`examples/plot-showcase.aelm` and `examples/csv-plot.aelm` exercise every feature below.

## Three trace sources

A plot can mix any combination of:

1. **Function traces** — `y = <expression>` evaluated against `x` over `x.range`.
2. **CSV source** — `source: "data/file.csv"` with column references in `x.col` / `y.col`.
3. **Inline samples** — `samples: [(x0, y0), (x1, y1), ...]` for direct point arrays.

### Function traces

```
traces {
    impulse: y = exp(-x) * sin(2*pi*5*x) label: "step response"
}
```

Built-in functions: `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `exp`, `log` (base 10), `ln`, `sqrt`, `abs`. Built-in constants: `pi`, `e`, and the Unicode `π` literal. Operators: `+ - * / ^` plus parenthesised grouping.

The expression is parsed once when the plot's IR is built and re-sampled to 512 evenly-spaced points across the X range. If the expression doesn't parse, an `E_PLOT_004` diagnostic is emitted with the trace span.

### CSV source

```
P_SCOPE: plot {
    place: (10, 0)
    size: (60, 25)
    source: "data/scope-capture.csv"
    x: { col: "time", range: 0..0.005, label: "t [s]" }
    y: { col: "voltage", label: "V" }
    decimation: { max_points: 2000 }
}
```

The path is resolved relative to the source `.aelm` file. The CSV must have a header row; column references can be either string names (`col: "time"`) or zero-based integers (`col: 0`).

The host (CLI / WASM bridge) is responsible for loading the file content. The Aelm CLI reads CSVs from disk automatically; in the VSCode extension the file map is threaded through the existing `parse_with_imports` pipeline. Missing files render the trace as empty (no error) so a missing data file never blocks the rest of the schematic from rendering.

### Inline samples

```
samples: [(0, 0), (1, 0.3), (2, 0.7), (3, 0.95), (4, 1.0)]
```

For small datasets that should ship inside the `.aelm` source. No CSV file, no decoder dependency.

## Required `x.range`

`x.range` is **mandatory** when the plot has function or sample traces. Missing it emits `E_PLOT_RANGE` at IR build time. CSV-only plots may omit `x.range` to auto-fit to the data extents (in practice you almost always want to set it explicitly).

`y.range` is optional — when omitted the renderer auto-fits to the trace data. Setting it explicitly gives a stable axis across edits.

## Decimation (LTTB)

Datasets with more than 2000 points (the default `max_points`) are reduced via the Largest-Triangle-Three-Buckets algorithm. The endpoints are always preserved; the algorithm picks the most visually significant intermediate points so the polyline shape stays faithful even for 100k-row CSV captures.

```
decimation: { max_points: 1000 }
```

## Dual Y axis

```
P3: plot {
    place: (15, 30)
    size: (60, 25)
    x:  { range: 0..0.001, label: "t [s]" }
    y:  { range: -5..5,  label: "V" }
    y2: { range: 0..100, label: "I [mA]" }
    traces {
        voltage: y = 5*sin(2*pi*1000*x) label: "V"
        current: y = 50 + 30*cos(2*pi*1000*x) label: "I" y2: true
    }
}
```

A trace binds to the secondary axis with `y2: true`. The right-side margin widens to make room for the y2 tick labels.

## Axis scale

```
x: { range: 0..0.005, label: "t [ms]", scale: 1000 }
```

`scale` is a **display-only** multiplier on tick labels — useful when the data is in seconds but you want to label the axis in milliseconds. The trace data and the renderer's internal coordinate math always use the underlying value; only the rendered tick text is multiplied.

## Grid lines

```
x: { range: 0..1, grid: true }
y: { range: -1..1, grid: true }
```

`grid: true` per axis emits dashed light-gray lines at every tick position.

## Inline trace style

```
traces {
    raw: y = sin(x) style {
        stroke_color: "#cc0000"
        stroke_width: 0.4
        dash: "4 2"
    }
}
```

`stroke_color`, `stroke_width`, and `dash` (space-separated mm lengths) override the per-trace defaults from the 6-color palette.

## Inline plot style

```
P1: plot {
    place: (...)
    size: (60, 25)
    x: { ... }
    y: { ... }
    traces { ... }
    style {
        background: "#fafafa"
        border_color: "#444"
    }
}
```

`background`, `border_color`, and `font_size` override the chrome around the plot area.

## Placement

`place:` accepts the same forms as `figures {}`:

- Absolute grid coordinates: `place: (50, 0)`
- Pin-relative: `place: U1.out(2, 4)` — anchors to a known instance pin

Pin-relative anchors that reference an unknown instance emit `E_PLOT_003`.

`size:` is in grid cells (1 cell = 2.54 mm by default), matching `figures { figure_rect ... size: ... }`.

## Diagnostics

| Code | When |
|------|------|
| `E_PLOT_001` | Two plots share the same id within one `plots {}` block. |
| `E_PLOT_RANGE` | A plot has function/sample traces but `x.range` was omitted. |
| `E_PLOT_003` | Pin-relative `place:` references an unknown instance. |
| `E_PLOT_004` | Trace expression failed to parse. |

## What plots are *not*

- They do not interact with electrical connectivity — DRC ignores them entirely.
- They do not auto-place; you specify every `place:` and `size:` by hand. (Same convention as the rest of Aelm's annotation layer.)
- They do not currently support log-axis, scatter-only, or histogram modes.
- The expression evaluator is intentionally simple — no user-defined functions, no multi-variable expressions, no derivatives. For complex post-processing, do it upstream and feed the result in via CSV.

## See also

- [DSL Notes](en-DSL-Notes) — the Phase 1 annotation layer.
- [DSL Figures](en-DSL-Notes#figures-block) — Phase 2.
- [DSL Math](en-DSL-Math) — the LaTeX typesetter for note bodies (Phase 3).
- [Feature Versions](en-Feature-Versions) — when each feature was introduced.
