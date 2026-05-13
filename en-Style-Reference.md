# Style Reference

> :book: [日本語版はこちら](ja-Style-Reference)

AELM uses `.astyle` stylesheet files to control the visual appearance of schematics. The syntax is CSS-like, with selectors targeting components and pseudo-elements, and property blocks defining colors, line widths, fonts, and visibility.

## File Structure

An `.astyle` file consists of rules, each with a selector and a property block:

```astyle
selector {
    property: value;
}
```

Comments use `//` for single-line:

```astyle
// This is a comment
* {
    stroke_color: #333333;
}
```

## Selectors

AELM supports four types of selectors:

### Universal Selector

The `*` selector matches all components in the schematic.

```astyle
* {
    stroke_color: #333333;
    stroke_width: 0.3mm;
}
```

### Type Selector

Matches all instances of a specific part type by name. Uses PascalCase matching the part definition name.

```astyle
Resistor {
    stroke_color: #0000ff;
    fill_color: #cce0ff;
}

NPN {
    stroke_color: #006600;
}
```

### ID Selector

Matches a specific component instance by its `#`-prefixed name. This has the highest priority in the cascade.

```astyle
#R1 {
    stroke_color: #ff0000;
    opacity: 0.6;
}

#Q1 {
    fill_color: #ffe0e0;
}
```

### Pseudo-Element Selectors

Target schematic-level visual elements that are not components. These are bare keywords (no `::` prefix):

| Pseudo-Element | Description |
|---------------|-------------|
| `background` | Schematic canvas background |
| `grid` | Grid lines |
| `wire` | Wire connections (`->` / `--`) |
| `bus` | Bus connections |
| `bundle` | Bundle-flattened wires (`==`) |
| `flow` | Flow-chart edges (`flow { A -> B }`) |
| `text` | General text labels |
| `net_label` | Net label text |
| `pin` | Pin stubs and pin text |
| `error` | DRC error markers |
| `note` | Free-standing text annotations (`notes { N1: note "..." }`). Cascades over the engine's `font_size` / `font_color` defaults before each note's own inline `style { ... }` block applies. |
| `plot` | Data plot frames (`plots { P1: plot { ... } }`). Controls the plot chrome — background, axis frame, grid lines, and text. Each plot's inline `style { ... }` takes precedence over the stylesheet rule. |
| `figure` | Decoration shapes (`figures { R: figure_rect ... }`). Sets shared defaults — stroke color, stroke width, fill, and corner radius — before each figure's inline `style { ... }` overrides apply. |

## Cascade Order

When multiple rules target the same element, the cascade order determines which properties take effect. Higher priority wins:

1. **Instance inline style** (`style { ... }`) -- highest priority
2. **Module style** (`module { style { ... } }`) -- high priority (overrides external `.astyle` for same selector)
3. **External `.astyle` file** -- standard priority
4. **Pseudo-element defaults** -- lowest priority (built-in theme defaults)

Within each level, selector specificity determines priority: ID selector > Type selector > Universal selector.
If two rules have the same specificity, the later rule in the file wins.

## Inline Styles

You can apply styles directly on an instance definition using a `style { ... }` block, without needing an external `.astyle` file. Inline styles have the highest cascade priority, overriding even ID selectors.

### Syntax

```
R1: Resistor(value: 10k) style {
    stroke_color: #ff0000;
    stroke_width: 0.3mm;
}
```

The `style { ... }` block is written as an instance-level property, similar to placement hints (`place:`, `rot:`, `mirror:`). It can be combined with other hints:

```
R1: Resistor(value: 10k) rot: 90 place: (5, 3) style {
    stroke_color: #ff0000;
    opacity: 0.6;
}
```

### Property Syntax

Inline style property syntax is identical to `.astyle` files. Each property ends with a semicolon:

```
style {
    property_name: value;
}
```

See the "Component Properties" section below for available properties and value types.

### Use Cases

Inline styles are particularly useful for:

- **Markdown embeds**: In ` ```aelm ` code blocks, external `.astyle` files cannot be referenced, making inline styles the only way to specify styles
- **Single component highlighting**: When you want a specific instance to stand out in a different color
- **Prototyping**: Quickly trying styles without creating an external file

### Choosing Between Inline and `.astyle`

| Use Case | Recommended Approach |
|----------|---------------------|
| Project-wide theme | `.astyle` file |
| Specific instance highlighting | Inline style or `.astyle` ID selector |
| Markdown embeds | Inline style (only option) |

## Properties

### Component Properties

These properties apply to component selectors (`*`, type, and ID):

| Property | Type | Description |
|----------|------|-------------|
| `stroke_color` | color | Outline/line color of the component symbol |
| `stroke_width` | length | Line width of the component symbol |
| `fill_color` | color | Fill color of the component body |
| `opacity` | float | Overall opacity (0.0 = transparent, 1.0 = opaque) |
| `font_size` | length | Text size for component labels |
| `font_color` | color | Text color for component labels |
| `visible` | boolean | Toggle component visibility |
| `rotation` | integer | Rotation in degrees (0, 90, 180, 270) |
| `pin_labels` | boolean | Override the symbol's per-pin `show_label` default (#146). `false` hides every pin name on the matched component; `true` restores them even when the symbol was authored with `show_label: false`. |
| `pin_numbers` | boolean | Override the symbol's per-pin `show_pin_number` default (#146). `true` surfaces pad numbers (`@N`) on the matched component. |

> **Deprecated (#133)**: `position:` and `lock_level:` used to be accepted on `#Id` selectors for reverse sync. They are now replaced by the `.aelm` inline hints `place:` and `lock:` respectively. Writing them in `.astyle` emits warnings W051 / W052 and has no effect on layout.

### Pin visibility cascade (#146)

Custom symbols can choose whether each pin should show its name
(`show_label:`) or pad number (`show_pin_number:`) at *authoring
time*. For consumers who want to override that choice without forking
the library, `.astyle` and instance-level `style { ... }` blocks
accept `pin_labels` and `pin_numbers` on any selector:

```astyle
/* Hide pin names on every Resistor instance */
.Resistor { pin_labels: false; }

/* But keep them on R1, and add pad numbers there too */
#R1 { pin_labels: true; pin_numbers: true; }
```

Or inline on a single instance:

```aelm
module Board {
    instances {
        R1: VendorResistorPart style { pin_labels: false; }
        R2: VendorResistorPart
    }
}
```

Precedence (highest → lowest):

1. Inline `style { ... }` block on the instance.
2. `#Id` selector in `.astyle`.
3. Type / class selector (`Resistor`, `.Resistor`).
4. Universal `*` selector.
5. The symbol definition's own `show_label` / `show_pin_number`
   values (baseline).

### Pseudo-Element Properties

Each pseudo-element supports a specific subset of properties:

| Property | Type | Applies To | Description |
|----------|------|-----------|-------------|
| `color` | color | `background`, `grid`, `wire`, `bus`, `plot` | General color |
| `sub_color` | color | `grid`, `plot` | Grid subdivision line color |
| `width` | length | `wire`, `bus`, `plot` | Line width |
| `visible` | boolean | `grid`, `wire`, `bus`, `pin`, `text`, `net_label` | Toggle visibility |
| `fill_color` | color | `plot` | Plot area background fill |
| `font_size` | length | `text`, `net_label`, `pin`, `note`, `plot` | Text size |
| `font_color` | color | `text`, `net_label`, `pin`, `note`, `plot` | Text color |
| `background_color` | color | `background` | Alias for `color` on background |
| `text_color` | color | `text` | Alias for `font_color` on text |
| `stroke_color` | color | `figure` | Default outline color for all figures |
| `stroke_width` | length | `figure` | Default outline width for all figures |
| `fill` | color | `figure` | Default fill color for all figures |
| `border_radius` | length | `figure` | Corner radius for `figure_rect` shapes (mm). `0` or absent = sharp corners. |

#### Note inline style (per-note)

Block-form notes (`notes { ... }`) accept a richer per-note `style { ... }` block that takes precedence over the `note { ... }` stylesheet rule:

| Property | Type | Description |
|----------|------|-------------|
| `font_size` | number (mm) | Text size |
| `fill` | color | Text colour (the inline-style equivalent of `font_color` on the stylesheet) |
| `font_weight` | `bold` / `normal` | Bold / regular |
| `font_style` | `italic` / `normal` | Italic / regular |
| `background` | `none` / `transparent` / `#rrggbb` | Memo card background. `none` skips the card so the text floats on the schematic. |
| `text_align` | `left` / `center` / `right` | Per-line horizontal alignment within the card. Default is `center`; the card itself stays centred on `place:` either way. |

Example:

```aelm
notes {
    N1: note "warning"
        place: (0, 0)
        style { font_weight: bold; fill: "#cc0000"; background: "none"; }

    N2: note [
        left-aligned
        memo body
    ]
        place: (5, 0)
        style { text_align: left; }
}
```

#### Figure inline style (per-figure)

Shapes inside `figures { ... }` accept a per-shape `style { ... }` block. These properties override any `figure { ... }` pseudo-element rule in the `.astyle` file:

| Property | Type | Description |
|----------|------|-------------|
| `stroke_color` | color | Outline color |
| `stroke_width` | length (mm) | Outline width |
| `fill` | color | Fill color (`none` or `transparent` = no fill) |
| `border_radius` | number (mm) | Corner radius for `figure_rect`. `0` or absent = sharp corners. |
| `stroke_dash` | string | Dash pattern, e.g. `"4 2"` (dash length, gap length in mm) |
| `stroke_cap` | `"butt"` / `"round"` / `"square"` | Line cap style |
| `stroke_join` | `"miter"` / `"round"` / `"bevel"` | Line join style |

Example — rounded label box with a cascade default from `.astyle`:

```astyle
/* my-board.astyle */
figure {
    stroke_color: #004488;
    border_radius: 1.5mm;
}
```

```aelm
figures {
    /* Inherits stroke_color and border_radius from the stylesheet */
    FRAME: figure_rect place: (0, 0) size: (20, 10)
        style { fill: "#e8f0ff"; }

    /* Overrides the sheet border_radius with a tighter value */
    BADGE: figure_rect place: (22, 0) size: (6, 4)
        style { stroke_color: "#cc6600"; fill: "#fff3e0"; border_radius: 2.0; }
}
```

## Value Types

### Colors

Hexadecimal color values with optional alpha channel:

| Format | Example | Description |
|--------|---------|-------------|
| `#RRGGBB` | `#ff0000` | Opaque color (red) |
| `#RRGGBBAA` | `#00000000` | Color with alpha (fully transparent black) |

### Lengths

Lengths are specified in millimeters:

```astyle
stroke_width: 0.3mm;
font_size: 2.5mm;
width: 0.5mm;
```

### Other Types

| Type | Examples | Description |
|------|----------|-------------|
| float | `0.6`, `1.0` | Decimal values, used for `opacity` |
| integer | `90`, `270` | Whole numbers, used for `rotation` |
| boolean | `true`, `false` | Toggle flags |
| tuple | `(3, 5)` | Coordinate pairs in grid units |
| keyword | `Auto`, `Wire` | Enumeration values |

## @import

Stylesheets can import other `.astyle` files using `@import`:

```astyle
@import "path/to/base-style.astyle";

// Override specific rules
#R1 {
    stroke_color: #ff0000;
}
```

Imported rules have lower priority than rules defined in the importing file. Import paths are relative to the importing file's directory.

## Complete Example

A full `.astyle` file demonstrating all selector types and common properties:

```astyle
// Background
background {
    color: #fffacd;
}

// Grid
grid {
    color: #4169e1;
    sub_color: #b0c4de;
    visible: true;
}

// Universal
* {
    stroke_color: #333333;
    stroke_width: 0.3mm;
    fill_color: #00000000;
    opacity: 1.0;
}

// Text
text {
    font_size: 2.5mm;
    font_color: #ff00ff;
}

// Wire
wire {
    color: #ff0000;
    width: 0.5mm;
}

// Type selector
Resistor {
    stroke_color: #0000ff;
    stroke_width: 0.4mm;
    fill_color: #cce0ff;
}

// ID selector (highest priority)
#R1 {
    stroke_color: #ff0000;
    opacity: 0.6;
}
```

## Pseudo-Element Reference

Detailed reference for each pseudo-element and its applicable properties.

### `background`

Controls the schematic canvas background.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `color` | color | `#ffffff` | Background color |
| `background_color` | color | `#ffffff` | Alias for `color` |

### `grid`

Controls grid line rendering.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `color` | color | `#cccccc` | Major grid line color |
| `sub_color` | color | `#eeeeee` | Sub-grid line color |
| `visible` | boolean | `true` | Show/hide grid |

### `wire`

Controls wire connection rendering.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `color` | color | `#000000` | Wire color |
| `width` | length | `0.3mm` | Wire line width |
| `visible` | boolean | `true` | Show/hide wires |

### `bus`

Controls bus connection rendering.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `color` | color | `#0000ff` | Bus color |
| `width` | length | `0.6mm` | Bus line width |
| `visible` | boolean | `true` | Show/hide buses |

### `bundle`

Controls the appearance of bundle-flattened wires (the individual signals
produced from a `MCU.i2c == SENSOR.i2c` expansion). When set, `bundle`
overrides both the built-in bundle color and any per-bundle
`style { line_width: ... }` block, so the `.astyle` is always authoritative.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `color` | color | `#003c78` | Bundle line / marker color |
| `width` | length | `0.4mm` | Bundle line width |

```astyle
bundle {
    color: #00a0ff;
    width: 0.5mm;
}
```

### `flow`

Controls the appearance of flow-chart edges (the cubic Bezier + arrow
head emitted for `flow { A -> B ->{yes} C }`).

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `color` | color | `#000000` | Curve / arrow / label color |
| `width` | length | `0.35mm` | Bezier stroke width |

```astyle
flow {
    color: #d13f3f;
    width: 0.5mm;
}
```

### `text`

Controls general text label rendering.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `font_size` | length | `2.0mm` | Text size |
| `font_color` | color | `#000000` | Text color |
| `text_color` | color | `#000000` | Alias for `font_color` |
| `visible` | boolean | `true` | Show/hide text |

### `net_label`

Controls net label text rendering.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `font_size` | length | `1.8mm` | Label text size |
| `font_color` | color | `#006600` | Label text color |
| `visible` | boolean | `true` | Show/hide net labels |

### `pin`

Controls pin stub and pin text rendering.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `font_size` | length | `1.5mm` | Pin name text size |
| `font_color` | color | `#666666` | Pin name text color |
| `visible` | boolean | `true` | Show/hide pin names |

### `error`

Controls DRC error marker rendering.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `color` | color | `#ff0000` | Error marker color |
| `font_size` | length | `1.5mm` | Error message text size |
| `font_color` | color | `#ff0000` | Error message text color |

### `note`

Controls the default appearance of free-standing text annotations in `notes { ... }` blocks. The three-layer cascade is: engine defaults → this `note { ... }` pseudo-element → per-note inline `style { ... }`.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `font_size` | length | `2.0mm` | Note text size |
| `font_color` | color | `#000000` | Note text color |

```astyle
note {
    font_size: 2.2mm;
    font_color: #333333;
}
```

### `plot`

Controls the chrome of data plot frames (`plots { P1: plot { ... } }`). The three-layer cascade is: engine defaults → this `plot { ... }` pseudo-element → per-plot inline `style { ... }`. See [DSL Plot — External `.astyle` cascade](en-DSL-Plot#external-astyle-cascade) for details.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `fill_color` | color | `#ffffff` | Plot area background fill (maps to inline `background`) |
| `color` | color | `#000000` | Axis frame / border color (maps to inline `border_color`) |
| `width` | length | `0.25mm` | Border line width (maps to inline `border_width`) |
| `sub_color` | color | `#cccccc` | Grid line color (maps to inline `grid_color`) |
| `font_size` | length | `1.8mm` | Tick label and axis label size |
| `font_color` | color | `#000000` | Tick / axis / legend text color (maps to inline `text_color`) |

```astyle
plot {
    fill_color: #f0f8ff;
    color: #003366;
    sub_color: #aaccdd;
    font_size: 2.0mm;
}
```

### `figure`

Controls the default appearance of all decoration shapes in `figures { ... }` blocks. The three-layer cascade is: engine defaults → this `figure { ... }` pseudo-element → per-figure inline `style { ... }`.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `stroke_color` | color | `#888888` | Outline color for all figures |
| `stroke_width` | length | `0.25mm` | Outline width for all figures |
| `fill` | color | `none` | Fill color for all figures |
| `border_radius` | length | `0` | Corner radius for `figure_rect` shapes (mm). `0` = sharp corners. |

```astyle
figure {
    stroke_color: #004488;
    stroke_width: 0.3mm;
    border_radius: 1.5mm;
}
```

Inline `style { ... }` on an individual figure always takes precedence over this rule. Properties not set in the inline style fall through to this pseudo-element, then to the engine defaults.
