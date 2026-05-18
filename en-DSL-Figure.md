# DSL Figure

> :book: [日本語版はこちら](ja-DSL-Figure)

`figures` are pure-decoration shapes that ride alongside the schematic without affecting electrical behaviour. DRC and routing ignore them. Use figures for grouping boxes, callout arrows, alignment guides, signal waveform sketches, and decorative geometry. This page covers all 13 primitives, the placement hints, the per-figure style block, the in-canvas interactions, and the `parametric` / `pattern` / `mirror` advanced kinds.

## Block layout

Every figure declares an `id`, a primitive keyword with required parameters, and an optional set of hints:

```
figures {
    BG: figure_rect place: (0, 0) size: (20, 12)
        style { stroke_color: "#0066cc"; fill_color: "#e8f0ff"; }

    GUIDE: line from: (0, 0) to: (10, 5)
        style { stroke_dash: "2 1"; }
}
```

The `figures { }` block must live inside a `module { }`. Author cannot place a `figures` block at the top level of a `.aelm` file.

## Primitives

### Closed shapes

| Keyword | Parameters | Notes |
|---|---|---|
| `figure_rect` | `place:` `(x, y)`, `size:` `(w, h)` | Axis-aligned rectangle. Inline `style { border_radius: 1.5mm; }` rounds the corners. |
| `circle` | `place:` `(cx, cy)`, `radius:` `r` | Circle centred on `place:`. |
| `ellipse` | `place:` `(cx, cy)`, `radius:` `(rx, ry)` | Ellipse centred on `place:`, with separate X/Y radii. |
| `triangle` | `place:` `(x, y)`, `size:` `(w, h)` | Upright isoceles triangle anchored on the bottom-left vertex; apex sits at `place + (w/2, h)`. |
| `polygon` | `place:` `(x, y)`, `points:` `[(dx, dy), ...]` | Closed polygon. Points are grid-cell offsets from `place:`. |

### Open shapes

| Keyword | Parameters | Notes |
|---|---|---|
| `line` | `from:` `(x, y)`, `to:` `(x, y)` | Straight segment between two world points. |
| `polyline` | `from:` `(x, y)`, `points:` `[(dx, dy), ...]` | Open polyline. Points are grid-cell offsets from `from:`. |
| `arc` | `center:` `(cx, cy)`, `radius:` `r`, `from_deg:` `θ₀`, `sweep_deg:` `Δθ` | Circular arc. Negative `sweep_deg` reverses direction. |
| `arrow` | `from:` `(x, y)`, `to:` `(x, y)` | Line with a small filled arrowhead at `to:`. |

### Text

| Keyword | Parameters | Notes |
|---|---|---|
| `figure_text` | `"text"`, `place:` `(x, y)` | Text label rendered at `place:`. Font/colour come from the cascaded style. |

<a id="parametric"></a>
### Parametric

A `parametric` figure is a curve defined by two expressions in `t`, sampled over a range and drawn as a polyline (or a cloud of dots).

```
SIN: parametric x: "t" y: "3 * sin(t)" t: (0, 6.28, 0.05) connect: line
    style { stroke_color: "#006600"; }
    place: (0, 0)
```

| Parameter | Meaning |
|---|---|
| `x:` `"expr"` | Expression for the x-coordinate (grid units). |
| `y:` `"expr"` | Expression for the y-coordinate (grid units). |
| `t:` `(start, end, step)` | Sample range and step size. `t` walks from `start` to `end` in `step` increments. |
| `connect:` | Either `line` (polyline through samples, default) or `none` (dot cloud, one circle per sample). |

The expression language understands:

- The free variable `t`.
- Numeric literals and the usual arithmetic operators `+ - * /`.
- `pow(a, b)`, `sqrt(x)`, `abs(x)`, `exp(x)`, `log(x)`.
- `sin(x)`, `cos(x)`, `tan(x)`, `atan(x)`, `atan2(y, x)`.
- `min(a, b)`, `max(a, b)`.

Sample density is capped — extremely small `step` values (e.g. `0.0001` over a wide range) raise an `E_FIG_007` diagnostic so accidental million-sample curves do not silently lock the renderer.

<a id="pattern--mirror"></a>
### Pattern (repetition)

`pattern` emits one or more synthetic copies of a source figure transformed by rotation or grid offset. The source figure stays as the original; the copies appear as separate items with id suffix `#1`, `#2`, … and inherit the source's style unless overridden on the pattern declaration.

Rotational pattern:

```
PETAL: polygon place: (5, 0) points: [(0, 0), (1, -2), (-1, -2)]
    style { fill_color: "#ffaa44"; }

FLOWER: pattern source: PETAL rotate_around: (0, 0) count: 8 step_deg: 45
```

Grid pattern:

```
DOT: circle place: (0, 0) radius: 0.5

GRID: pattern source: DOT axis_replicate: (count_x: 5, count_y: 3, dx: 2, dy: 2)
```

| Mode | Required keys |
|---|---|
| `rotate_around: (cx, cy) count: N step_deg: Δθ` | Generates `N` rotated copies; the i-th copy is rotated by `i * Δθ` about `(cx, cy)`. |
| `axis_replicate: (count_x: nx, count_y: ny, dx: Δx, dy: Δy)` | Generates an `nx × ny` grid (minus the origin) translated by `(i * Δx, j * Δy)` grid cells. |

### Mirror (reflection)

`mirror` emits a single reflected copy of a source figure across an axis or arbitrary line. The expanded copy has id `<mirror_id>#1`. Just like patterns, the source itself is unchanged.

```
WAVE: parametric x: "t" y: "3 * sin(t)" t: (0, 6.28, 0.05) connect: line
    style { stroke_color: "#006600"; }
    place: (0, 0)

MR_X: mirror source: WAVE axis: x
    style { stroke_color: "#cc0000"; }
```

| Axis form | Meaning |
|---|---|
| `axis: x` | Left-right flip — negates the x-coordinate, mirror line is the vertical Y axis. |
| `axis: y` | Up-down flip — negates the y-coordinate, mirror line is the horizontal X axis. |
| `axis_line: from (x₁, y₁) to (x₂, y₂)` | Reflection across an arbitrary line through two world points. |

The source figure's own `place:` offset is propagated through the mirror, so a mirror copy follows when the source figure is dragged.

## Placement hints

These hints can be applied to any figure primitive:

| Hint | Effect |
|---|---|
| `place: (x, y)` | Translation offset applied after the body geometry (grid units, half-grid steps allowed). |
| `z: <int>` | Stacking order. Lower = behind, higher = in front. Defaults to `0`. |
| `rot: 0 / 90 / 180 / 270` | Rotation about the figure's anchor (clockwise). |
| `lock: <level>` | Pin the figure in place — `unlocked` / `group_locked` / `layout_locked` / `route_locked` / `full_locked`. |
| `visible: true / false` | `false` hides the geometry but keeps a small diamond marker on the canvas as a hit target. |
| `interactive: true / false` | `false` removes the figure from WebView hit testing — clicks pass through to whatever is behind it. |
| `style { ... }` | Per-figure inline style — see [Style Reference](en-Style-Reference#figure-inline-style-per-figure). |

`place:` is the only way to position `parametric`, `pattern`, and `mirror` figures — they have no body-level anchor of their own.

### Half-grid snapping

Drag operations write `place:` back in 0.5-step full-grid units (1.27 mm). Hand-written sources can use the same fractional notation:

```
F: circle place: (4, 4) radius: 1
    place: (2.5, -0.5)
```

## In-canvas interactions

On the WebView preview:

| Gesture | Effect |
|---|---|
| Click | Select the figure; revealing the corresponding source line. |
| Drag (body) | Shift the figure by the snapped delta. Body keywords (`from:` / `to:` / `place:` / `center:`) move together, leaving `size:` / `radius:` untouched. |
| Drag (vertex) | For `polygon` / `polyline`, each vertex carries a small handle that rewrites a single `(x, y)` pair inside `points: [...]`. |
| `R` key | Advance `rot:` by 90°. |
| `L` key | Toggle `lock:` between `unlocked` and `layout_locked`. |
| `V` key | Flip `visible:`. |
| `Del` key | Remove the entire `<id>: ...` block. |
| Right-click | Context menu (rotate / lock / visibility / toggle interactive / delete). |

Expanded copies from `pattern` / `mirror` (id with `#`) carry their own interactive items: dragging shifts the parent metadata's `place:` so the reflection or rotation tracks the new position, and hovering a mirror copy draws a dashed guide along the mirror axis.

## Style

See [Style Reference — `figure` selector](en-Style-Reference#figure-selector) for the full property list. The cascade is:

1. `.astyle` `figure { ... }` defaults.
2. Per-figure inline `style { ... }`.

Mirror / pattern expanded copies inherit the source figure's style unless the metadata declaration overrides it.

```astyle
figure {
    stroke_color: #004488;
    stroke_width: 0.25mm;
    border_radius: 1.5mm;
}
```

## Diagnostics

| Code | Trigger |
|---|---|
| `E_FIG_006` | Parametric expression fails to parse (syntax error in `x:` / `y:`). |
| `E_FIG_007` | Sample count exceeds the safe ceiling — `t_step` too small for the range. |
| `E_FIG_008` | `pattern` or `mirror` references a non-existent source figure. |
| `E_FIG_009` | `pattern` / `mirror` references its own id (cycle). |

## See also

- [DSL Notes](en-DSL-Notes) — sibling text-annotation block.
- [DSL Plot](en-DSL-Plot) — data-plot annotation block.
- [Style Reference](en-Style-Reference) — figure-related style properties.
- [Editor Interactive Core](en-Editor-Interactive-Core) — drag / rotate / lock gesture matrix.
- [Feature Versions](en-Feature-Versions) — when each figure feature was introduced.
