# DSL Timing (Timing Charts)

> :book: [日本語版はこちら](ja-DSL-Timing)

Aelm draws datasheet-style digital timing diagrams from a module-level `timing {}` block. Charts are pure decoration — DRC and routing skip them entirely. They render as part of the schematic (`aelm render`, `aelm export-svg`, the editor canvas) and as figures in `aelm doc` documents. Available from `0.7.0`.

## Quick example

```
module SPI_Master {
    timing {
        T1: timing_chart {
            place: (0, 0)
            size: (100, 40)
            period: "100ns"

            signals {
                SCK:   wave "0pPpPpPpP0" label: "SCK"
                MOSI:  wave "x=.=.=.=.x" data: ["D7","D6","D5","D4"] label: "MOSI"
                MISO:  wave "z=.=.=.=.z" data: ["Q7","Q6","Q5","Q4"] label: "MISO" phase: 0.5
                CS_N:  wave "10.......1" label: "CS" active: low
            }

            edges {
                SCK -> MOSI   at: 1  label: "t_su(DI)" style: dimension
                SCK -> MISO   at: 2  label: "t_v(DO)"  style: dimension
                CS_N -> SCK   at: 1  label: "t_css"    style: dimension
            }

            config {
                hscale: 2
                head_text: "SPI Mode 0 (CPOL=0, CPHA=0)"
                foot_text: "f_SCK = 10 MHz"
                grid: true
                frame: true
            }
        }
    }
}
```

## Chart structure

Each chart is `<id>: timing_chart { ... }`. Chart ids must be unique within the module (`E_TIMING_ID`).

| Property | Meaning |
|---|---|
| `place: (x, y)` | Top-left position. A pin-relative `place:` (anchored to an instance pin) is also accepted; an unknown instance or pin reports `E_TIMING_PLACE`, as does a pin-relative anchor on an instance expanded into units |
| `size: (w, h)` | Chart size in grid cells (default `(80, 30)`); width and height must be positive (`E_TIMING_SIZE`) |
| `period: "100ns"` | Display label only. It is not parsed and never scales the drawing |
| `lock:` | Lock level, same as other annotations |
| `signals { ... }` | Waveforms (see below) |
| `edges { ... }` | Timing-constraint annotations |
| `cursors { ... }` | Vertical cursor lines at specific time slots |
| `markers { ... }` | Text annotations placed on waveforms |
| `ranges { ... }` | Time-range brackets, braces, or lines |
| `comments { ... }` | Text annotations with optional leader arrows |
| `protocol <name> { ... }` | Waveforms generated from data (SPI / I2C / UART) |
| `config { ... }` | Decoration options |

## Wave characters

A wave string has one character per time slot.

| Char | Meaning | Drawn as |
|---|---|---|
| `1` | High | Upper horizontal line |
| `0` | Low | Lower horizontal line |
| `p` | Positive clock | L -> H -> L pulse |
| `n` | Negative clock | H -> L -> H pulse |
| `P` | Positive clock with arrow | `p` plus an edge arrow |
| `N` | Negative clock with arrow | `n` plus an edge arrow |
| `z` | High impedance | Dashed mid-level line |
| `x` | Unknown / don't care | Hatched fill |
| `.` | Continue previous state | Extends the preceding slot |
| `\|` | Time gap | Broken-line mark |
| `=` | Bus (data) | Diamond transition with a data label inside |
| `2`-`9` | Bus (colored) | Diamond transition, colored |
| `u` | Analog ramp up | Rising slanted line |
| `d` | Analog ramp down | Falling slanted line |

Any other character reports `E_TIMING_WAVE`. An empty wave string is also `E_TIMING_WAVE`.

## Signals

```
signals {
    SIG:  wave "01..10" label: "Signal Name" data: ["A","B"] phase: 0.3
    CS:   wave "10..01" active: low
    OUT:  wave "0.1..0" rise: 0.3 fall: 0.1
    TX:   bits [0xA5] order: msb_first label: "TX Data"
}
```

Signal ids must be unique within the chart (`E_TIMING_ID`). The `wave` keyword may be followed by an optional colon (`wave: "..."`).

| Attribute | Meaning | Diagnostic |
|---|---|---|
| `label: "..."` | Display name (defaults to the id) | - |
| `data: ["..", ..]` | Labels for the `=` slots, in order | `E_TIMING_DATA` when the count differs from the number of `=` slots |
| `phase: f` | Sub-slot offset of the waveform, `0.0`-`1.0` of one slot (setup/hold skew) | `E_TIMING_PHASE` outside range |
| `active: low` | Overbar over the signal name; display only | `E_TIMING_ACTIVE` for any other keyword |
| `rise: f` / `fall: f` | Per-signal transition width as a fraction of a slot (default `0.15`), `0.01`-`0.49` | `E_TIMING_RISE` outside range |
| `bits [0xA5, ...]` | Expanded into a `0`/`1` wave when the IR is built; exclusive with `wave` | `E_TIMING_BITS` |
| `order: msb_first \| lsb_first` | Bit order of `bits` (default `msb_first`) | `E_TIMING_ORDER` for any other keyword |
| `width: N` | Explicit bit width of `bits`, `1`-`64`. Default: the smallest of 8/16/32/64 that holds the largest value | `E_TIMING_BITS` on a `wave` signal, out of range, or a value wider than `width:` |
| `data_points: [f, ...]` | Analog waveform: amplitude samples (`0.0`-`1.0`) mapped to the signal row height. Exclusive with `wave` and `bits` | `E_TIMING_DATA_POINTS` on empty list, non-finite value, or combined with `wave` / `bits` |
| `interpolation: linear \| spline` | Curve fitting for `data_points` (default `linear`). `linear` draws straight segments; `spline` draws a smooth cubic spline | `E_TIMING_INTERPOLATION` for any other keyword or without `data_points` |

Analog waveform example:

```
signals {
    CLK:   wave "pPpPpPpP"
    INPUT: data_points: [0.0, 0.3, 0.7, 1.0, 0.8, 0.5, 0.2, 0.0] label: "Analog Input" interpolation: spline
}
```

Examples: `bits [0xA5]` expands to `10100101`; `bits [0xA5] width: 16` expands to `0000000010100101`. When several `bits` values are listed, they are concatenated. `W_TIMING_LENGTH` (warning) is reported when a `bits` expansion has a different length than another signal in the chart.

### Signal groups

Signals can be grouped under a title. The group label is drawn as a header row.

```
signals {
    ["Input"] {
        CLK:  wave "pPpPpP" label: "CLK"
        DIN:  wave "0.1..0" label: "DIN"
    }
    ["Output"] {
        DOUT: wave "z.=..z" data: ["Q"] label: "DOUT"
    }
}
```

## Edges

`edges {}` draws timing constraints between two signals. Slot indices are 0-based.

```
edges {
    SIG_A -> SIG_B   at: 2  label: "t_prop"
    CLK -> DATA      at: 1  label: "t_su = 5ns"  style: dimension
    OUT -> OUT       at: 3  label: "t_r = 10ns"  style: rise_time
    CLK -> DATA      at: 2  label: "t_hold"  anchor: edge
    SIG_A ~> SIG_B   from: 1  to: 3  label: "t_w"
    CLK <-> DATA     at: 2  label: "t_sym"
}
```

The arrow token selects the default style: `->` arrow, `~>` wavy arrow, `<->` double-headed arrow. `style:` overrides it.

| `style:` | Drawn as | Typical use |
|---|---|---|
| `arrow` | Straight arrow | Causality, propagation delay |
| `wave` | Wavy arrow | Durations, periods |
| `bidirect` | Double-headed arrow | Symmetric time relations |
| `dimension` | Dimension line (horizontal bar, vertical ticks, centered label) | setup / hold / propagation |
| `rise_time` | Rise-time marker (10%-90%) | `t_r` |
| `fall_time` | Fall-time marker | `t_f` |

| Key | Meaning |
|---|---|
| `at: N` | Slot used for both signals |
| `from: N` / `to: N` | Separate slots for the source and target signal |
| `label: "..."` | Text drawn on the annotation |
| `anchor: edge` (default) | Snap to the 50% point of the transition |
| `anchor: slot` | Place on the slot boundary |
| `offset: N` | Stacks dimension lines on additional tiers |
| `font_size: f` | Label font size override in mm. When absent, the renderer picks a style-dependent default |

Edge diagnostics:

- `E_TIMING_EDGE` - an endpoint is not declared in the chart's signals, an unknown `style:` / `anchor:` keyword, or a `rise_time` / `fall_time` marker on a `from` signal that has no transition (or one running the other way) at the edge's slot.
- `E_TIMING_SLOT` - `at:` is at or beyond the shorter wave, or `from:` / `to:` is beyond its own signal's wave.
- `E_TIMING_ANCHOR` - an explicit `anchor: edge` lands on a slot where the signal has no transition.

## Cursors

`cursors {}` draws vertical lines at specific time slots. Each entry has an id and a slot position.

```
cursors {
    c1: 2 label: "Sample 1"
    c2: 5 label: "Sample 2"
    c3: 1 height: signals from: clk to: data
    c4: 3.5
}
```

Cursor ids must be unique within the chart (`E_TIMING_ID`). Slot positions are fractional (e.g. `3.5` for mid-slot placement).

| Key | Meaning |
|---|---|
| `label: "..."` | Text label drawn at the top of the cursor line |
| `height: full` | Spans the entire signal area (default) |
| `height: signals from: SIG_A to: SIG_B` | Spans from one signal row to another (inclusive) |
| `height: absolute y0: f y1: f` | Absolute Y coordinates in grid cells relative to the chart origin |

An unknown signal in `height: signals`, or an invalid `height:` keyword, reports `E_TIMING_CURSOR`.

## Markers

`markers {}` places text annotations on a waveform at a specific slot. Each entry names the target signal, the slot, the text, and optional positioning.

```
markers {
    input 0 "Sample n" anchor: above
    input 6 "Sample n + 6" anchor: above
    data 12 "Sample n data" anchor: below
}
```

| Key | Meaning |
|---|---|
| `anchor:` | `above` (default), `below`, `left`, `right` — where the label sits relative to the waveform |
| `offset: f` | Distance in mm away from the default anchor position |

An unknown signal, an invalid `anchor:` keyword, or a slot beyond the wave length reports `E_TIMING_MARKER`.

## Ranges

`ranges {}` draws bracket, brace, or line annotations spanning a time range. Each entry is a set of key-value pairs on a single line. Slot indices are 0-based. When `signal:` targets a specific row, spacing between signals is automatically expanded.

```
ranges {
    from: 0 to: 4 label: "Setup" position: above signal: "CLK" style: brace
    from: 2 to: 7 label: "Valid Data" position: below signal: "DATA" style: bracket
    from: 0 to: 9 label: "Full Cycle" position: below style: bracket
    from: 0 to: 2 label: "Signals" position: left style: bracket
}
```

| Key | Meaning |
|---|---|
| `from: N` | Start slot (required) |
| `to: N` | End slot (required, `E_TIMING_RANGE` when `from > to`) |
| `label: "..."` | Annotation text |
| `position:` | `above`, `below` (default), `left`, `right`. Left/right draw vertical brackets; `from`/`to` are signal indices (0-based row order) |
| `style:` | `bracket` (default, inward ticks), `brace` (smooth Bézier `{}`), `line` (no ticks) |
| `offset: N` | Stacks multiple ranges at increasing distance (0-based tier) |
| `signal: "ID"` | Attach to a specific signal row instead of the chart edges |

## Comments

`comments {}` places text annotations with optional leader arrows at chart coordinates. Each entry starts with `text:` followed by positioning keys.

```
comments {
    text: "Start of Clock" at: (8, -1)
    text: "Device Ready" at: (20, 5) arrow: CS 2
    text: "Data Valid" at: (20, 2) arrow: DATA 4
    text: "Alert" at: CLK 3 arrow: DATA 3 style: elbow
}
```

| Key | Meaning |
|---|---|
| `at: (x, y)` | Absolute position in grid cells relative to the chart origin |
| `at: SIG N` | Position at a signal row and slot |
| `arrow: SIG N` | Draw a leader line to the named signal at slot N |
| `style: straight` | Straight leader line (default) |
| `style: elbow` | Right-angle routed leader line |

An unknown signal in `at:` or `arrow:`, or missing `at:`, reports `E_TIMING_COMMENT`.

## Config

```
config {
    hscale: 2
    head_text: "SPI Mode 0"
    foot_text: "f_SCK = 10 MHz"
    grid: true
    frame: true
    separator: true
    slot_labels: true
}
```

| Key | Type | Default | Meaning |
|---|---|---|---|
| `hscale` | number > 0 | `1` | Horizontal scale multiplier |
| `head_text` | string | none | Header text above the chart |
| `foot_text` | string | none | Footer text below the chart |
| `grid` | bool | `false` | Dashed vertical lines at slot boundaries |
| `frame` | bool | `false` | Rounded frame around the chart |
| `separator` | bool | `false` | Horizontal rules between signals |
| `slot_labels` | bool | `false` | Slot numbers along the time axis |
| `skin` | string | none | Accepted and stored; reserved for stylesheet skins and has no visual effect yet |

An unknown key, a value of the wrong type, or a non-positive `hscale` reports `E_TIMING_CONFIG`.

## Protocol blocks

Instead of hand-writing waves, a `protocol <name> {}` block expands your data into the waveform an oscilloscope would show. Supported protocols: `spi`, `i2c`, `uart` (anything else is `E_TIMING_PROTO`). A protocol block can coexist with `signals {}`: generated signals come first, followed by the signals you wrote, and generated ids (`CS`, `SCK`, ...) must not collide with them (`E_TIMING_ID`). The generated rows go through the same validation as written signals.

### SPI

```
protocol spi {
    mode: 0
    bits: 8
    cs_active: low
    clk_idle: 2
    frames {
        { mosi: [0xA0]  miso: [0xFF]  label: "CMD" }
        { mosi: [0x55]  miso: [0x42]  label: "DATA" }
    }
}
```

Generates `CS`, `SCK`, `MOSI` and `MISO`. Words are shifted MSB first.

| Key | Values | Default |
|---|---|---|
| `mode` | `0`-`3` (CPOL/CPHA) | `0` |
| `bits` | word width `1`-`32` | `8` |
| `cs_active` | `low` / `high` | `low` |
| `clk_idle` | idle slots (SCK idle, CS inactive) before, between and after frames, `1`-`64` | `1` |

Frame keys: `mosi: [...]`, `miso: [...]`, `label: "..."`. Each `label` becomes a dimension annotation over the chip-select assertion.

### I2C

```
protocol i2c {
    speed: standard
    address_bits: 7
    frames {
        { type: start }
        { type: address  addr: 0x50  rw: write }
        { type: data     bytes: [0x41, 0x42, 0x43] }
        { type: stop }
    }
}
```

Generates `SCL` and `SDA` (START, address MSB first plus R/W, ACK, data bytes, STOP). A `start` frame while a transaction is open is a repeated START.

| Key | Values | Default |
|---|---|---|
| `speed` | `standard` / `fast` / `fast_plus` (sets how sloped the edges are) | `standard` |
| `address_bits` | `7` / `10` | `7` |

Frame types: `start`, `stop`, `address` (`addr:`, `rw: write|read`, optional `ack: ack|nack`), `data` (`bytes: [...]`, optional `ack: ack|nack`).

### UART

```
protocol uart {
    baud: 9600
    data_bits: 8
    parity: none
    stop_bits: 1
    frames {
        { tx: [0x48, 0x65, 0x6C] }
    }
}
```

Generates `TX`: for each word a start bit, data bits LSB first, optional parity, then the stop bit(s).

| Key | Values | Default |
|---|---|---|
| `baud` | positive integer | `9600` |
| `data_bits` | `5`-`9` | `8` |
| `parity` | `none` / `even` / `odd` | `none` |
| `stop_bits` | `1` / `2` | `1` |

### Protocol diagnostics

| Code | Meaning |
|---|---|
| `E_TIMING_PROTO` | Unsupported protocol name |
| `E_TIMING_PROTO_MODE` | SPI `mode` is not an integer in `0`-`3` |
| `E_TIMING_PROTO_ADDR` | I2C `addr` does not fit the configured address width |
| `E_TIMING_PROTO_FRAME` | Invalid frame: missing or empty `frames {}`, unknown frame key, wrong value type, value out of range, missing `type` / `rw` / `addr` / `bytes` / `tx`, or a frame list that cannot be encoded |
| `E_TIMING_PROTO_CONFIG` | Unknown, repeated or out-of-range protocol attribute, an invalid keyword value, or more than one `frames {}` block |

A protocol block that reports any error contributes no signals.

## Error code reference

| Code | Severity | Meaning |
|---|---|---|
| `E_TIMING_ID` | error | Duplicate chart id or signal id |
| `E_TIMING_PLACE` | error | Pin-relative `place:` names an unknown instance or pin, or an instance expanded into units |
| `E_TIMING_SIZE` | error | `size:` width or height is not a positive number |
| `E_TIMING_WAVE` | error | Empty wave, or a character outside the wave table |
| `E_TIMING_DATA` | error | `data:` length differs from the number of `=` slots |
| `E_TIMING_BITS` | error | `bits` combined with `wave`, empty `bits`, bad `width:`, or a value wider than `width:` |
| `E_TIMING_RISE` | error | `rise:` / `fall:` outside `0.01`-`0.49` |
| `E_TIMING_PHASE` | error | `phase:` outside `0.0`-`1.0` |
| `E_TIMING_ACTIVE` | error | `active:` value other than `low` |
| `E_TIMING_ORDER` | error | `order:` value other than `msb_first` / `lsb_first` |
| `E_TIMING_EDGE` | error | Unknown edge signal, unknown `style:` / `anchor:` keyword, or a `rise_time` / `fall_time` marker without a matching transition |
| `E_TIMING_SLOT` | error | Edge slot index beyond the wave length |
| `E_TIMING_ANCHOR` | error | `anchor: edge` at a slot without a transition |
| `E_TIMING_CURSOR` | error | Unknown signal in `height: signals`, invalid `height:` keyword, or duplicate cursor id |
| `E_TIMING_MARKER` | error | Unknown signal, invalid `anchor:` keyword, or slot beyond wave length |
| `E_TIMING_COMMENT` | error | Unknown signal in `at:` or `arrow:`, or missing `at:` position |
| `E_TIMING_RANGE` | error | Missing `from:` / `to:`, or `from > to` |
| `E_TIMING_DATA_POINTS` | error | Empty `data_points`, non-finite value, or combined with `wave` / `bits` |
| `E_TIMING_INTERPOLATION` | error | Unknown `interpolation:` keyword, or used without `data_points` |
| `E_TIMING_CONFIG` | error | Unknown `config` key, wrong value type, or non-positive `hscale` |
| `E_TIMING_PROTO` | error | Unsupported protocol name |
| `E_TIMING_PROTO_MODE` | error | Invalid SPI mode |
| `E_TIMING_PROTO_ADDR` | error | I2C address out of range |
| `E_TIMING_PROTO_FRAME` | error | Invalid protocol frame |
| `E_TIMING_PROTO_CONFIG` | error | Invalid protocol attribute or repeated `frames {}` |
| `E_TIMING_SYNTAX` | error | Malformed timing block content (for example an unparsable number) |
| `W_TIMING_LENGTH` | warning | A `bits` expansion has a different length than another signal |
| `W_TIMING_EMPTY` | warning | Chart declares neither signals nor a `protocol` block (a protocol-only chart is not reported) |

## See also

- [DSL Figure](en-DSL-Figure), [DSL Plot](en-DSL-Plot) - other annotation primitives
- [Style Reference](en-Style-Reference) - stylesheet cascade
