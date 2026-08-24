# DSL Field Display (`fields {}`)

> :book: [日本語版はこちら](ja-DSL-Fields)

`fields {}` controls which pieces of information about an instance are drawn
on the schematic -- designator, value, part type name, MPN, custom metadata
keys -- and where/how each is drawn. Declared once at the part level as the
library default, and optionally overridden per-instance.

## Standard fields

Every instance implicitly has these fields; no declaration is needed to
reference them in a `fields {}` block:

| Field ID | Source | Default visibility | Description |
|----------|--------|---------------------|--------------|
| `designator` | instance name (net-tap: bound net name) | visible | R1, U1, GND, ... |
| `value` | `value` param, or first param | visible, **except when the part's `symbol:` template is `ic`** (hidden by default) | 10k, 100n, ... |
| `type_name` | part/instance type name | hidden | Resistor, TK15A20D, ... |
| `footprint` | `footprints { default: ... }` | hidden | 0603, SOT-23, ... |
| `mpn` | `metadata { mpn: ... }` | hidden | Manufacturer part number |
| `manufacturer` | `metadata { manufacturer: ... }` | hidden | Manufacturer name |
| `datasheet` | `metadata { datasheet: ... }` | hidden | Datasheet URL |
| `description` | `metadata { description: ... }` | hidden | Part description |

Any other key in `metadata { ... }` is automatically available as a
**custom field**, hidden by default until declared visible in a `fields {}`
block. `params {}` values other than `value` are likewise referenceable by
name.

## Part-level defaults

```
part TK15A20D {
    pins { drain: passive @1  gate: passive @2  source: passive @3 }
    symbol: transistor_nmos_enh
    metadata {
        mpn: "TK15A20D"
        manufacturer: "Toshiba"
        rating: "200V/15A"            // custom field (free-form key)
    }
    fields {
        designator: { visible: true, offset: (3, -1), anchor: left_bottom }
        value:      { visible: false }
        type_name:  { visible: true, offset: (3, 1), anchor: left_top, font_size: 1.5 }
        mpn:        { visible: true, offset: (3, 2), anchor: left_top }
        rating:     { visible: true, offset: (3, 3), anchor: left_top, font_size: 1.2 }
    }
}
```

## Field properties

| Property | Type | Default | Description |
|----------|------|---------|--------------|
| `visible` | bool | field-dependent (table above) | Show/hide this field |
| `offset` | `(dx, dy)` | auto-placed | Grid-unit offset from the symbol origin (symbol-local, follows mirror/rotate) |
| `anchor` | enum | `middle` | Text anchor -- 9-way shorthand (below) or a horizontal-only value (`left`/`middle`/`right`) |
| `v_anchor` | enum | `middle` | Vertical text anchor override: `top` / `middle` / `baseline` / `bottom` (use together with a horizontal-only `anchor`) |
| `font_size` | number (mm) | stylesheet default (1.8mm) | Font size |
| `font_weight` | `normal` \| `bold` | `normal` | Font weight |
| `rotation` | number (deg) | 0 | Text rotation |
| `color` | hex color | stylesheet `font_color` | Text color |
| `format` | string | none | `${field_id}` template (below) |

> **Note**: `anchor` here is the **text anchor** (equivalent to SVG's
> `text-anchor`). This is distinct from `label_anchor` (a symbol template
> property that controls where the designator label attaches on the symbol)
> and from the anchor semantics of `place:` -- do not confuse the three.

## Anchor shorthand (9-way)

`anchor` sets both the horizontal and vertical text anchor with one token:

```
anchor: left_top       ┌──text
anchor: middle_top       text (top-centered)
anchor: right_top                text──┐

anchor: left           ├──text
anchor: middle           text (centered)
anchor: right                    text──┤

anchor: left_bottom    └──text
anchor: middle_bottom    text (bottom-centered)
anchor: right_bottom             text──┘
```

| Shorthand | H anchor | V anchor |
|-----------|----------|----------|
| `left_top` | left | top |
| `left` (= `left_middle`) | left | middle |
| `left_bottom` | left | bottom |
| `middle_top` | middle | top |
| `middle` (= `middle_middle`) | middle | middle |
| `middle_bottom` | middle | bottom |
| `right_top` | right | top |
| `right` (= `right_middle`) | right | middle |
| `right_bottom` | right | bottom |

`left`, `middle`, `right` alone default `v_anchor` to `middle`; an explicit
`v_anchor` overrides that default (kept for backward compatibility). For a
`baseline` vertical anchor (not expressible via the shorthand), combine a
horizontal-only `anchor` with an explicit `v_anchor: baseline`.

`offset` is a grid-unit offset from the symbol origin (body center),
symbol-local -- it follows the instance's own mirror/rotation. Omitting
`offset` falls back to auto-placement (the same placement logic the
designator/value labels have always used).

**Interactive editing**: in VSCode, select a field label and drag it to
reposition (writes back to `offset`), or press a numpad key `1`-`9` while
the label is selected to switch its anchor:

```
7: left_top      8: middle_top      9: right_top
4: left          5: middle          6: right
1: left_bottom   2: middle_bottom   3: right_bottom
```

## Instance-level overrides

`instances { ... }` accepts the same `fields {}` block as an inline hint,
overriding the part's own defaults per-property (unspecified properties
still inherit from the part-level declaration, which in turn inherits from
the builtin defaults above):

```
instances {
    QA: TK15A20D place: (40, 40) fields {
        type_name: { visible: true }
        rating: { visible: true, offset: (5, 2) }
    }
}
```

Cascade order (highest priority first): instance `fields {}` -> part
`fields {}` -> builtin default.

## Stylesheet decoration control

Stylesheets only control **decoration** -- `color`, `font_size`,
`font_weight`. Structural properties (`visible`, `offset`, `anchor`,
`format`) are not settable from a stylesheet; a `.astyle` rule that tries to
set one emits a `W_STYLE_001` warning and is ignored.

```
style {
    * {
        fields.designator.color: "#333333"
        fields.designator.font_size: 2.0
        fields.value.font_weight: bold
    }

    TK15A20D {
        fields.type_name.color: "#0066cc"
        fields.type_name.font_size: 1.5
    }

    #QA {
        fields.rating.color: "#cc0000"
    }
}
```

Decoration cascade (highest priority first): instance `fields {}` decoration
values -> `#instance` selector -> `TypeName` selector -> `*` selector ->
part `fields {}` decoration values -> engine defaults.

## Format strings

`format` composes multiple fields' raw values into one displayed field.
Expansion is exactly one level deep (a referenced field's own `format`, if
any, is never consulted, so no cycle is possible); an empty referenced value
omits its placeholder, and an unresolvable field ID emits a `W_FIELD_001`
warning and expands to an empty string.

```
fields {
    detail: { visible: true, format: "${manufacturer} ${mpn} (${rating})",
              offset: (3, 3), anchor: left_top }
}
```

A field ID that only exists via `format` (no standard/param/metadata value
source of its own) is a **virtual field** -- display-only, excluded from
`extract_bom` output.

## `fields {}` vs `notes {}`

| | `fields {}` | `notes {}` |
|---|---|---|
| Purpose | Structured part metadata | Free-text annotation |
| BOM integration | Yes (`extract_bom` includes custom fields; virtual fields excluded) | No |
| Cascade | Inherits from part definition -> instance override | No cascade -- each note is independent |
| Anchoring | Symbol-origin relative (`offset`, `anchor`) | Absolute `place:`, or pin/instance/connection relative |
| Typical use | MPN, rating, custom manufacturer data | Design rationale, TODOs, callouts |

Use `fields {}` when the text is *data about the part* that should flow
through the BOM and inherit consistently across instances of the same part.
Use `notes {}` for free-standing commentary that isn't part data.

## Compatibility

Files with no `fields {}` block render exactly as before: `designator`
visible, `value` visible except on `ic`-templated symbols, all other fields
hidden. `metadata {}` and `notes {}` are unaffected.

## See Also

- [DSL Part Definition](en-DSL-Part-Definition) -- Metadata block, symbol templates
- [DSL Notes](en-DSL-Notes) -- Free-text annotations
- [Style Reference](en-Style-Reference) -- Stylesheet cascade and selectors
- [DSL Module Definition](en-DSL-Module-Definition) -- Instance-level `fields {}` overrides
