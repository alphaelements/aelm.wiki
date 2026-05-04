# DSL Module Definition

> :book: [日本語版はこちら](ja-DSL-Module-Definition)

A **module** is the primary building block for circuits in AELM. It groups component instances together, wires them up, and optionally exposes ports so the module itself can be reused as a sub-circuit inside other modules.

## Overview

Modules come in two flavors:

- **Top-level (flat) modules** -- Stand-alone circuits with no ports. These represent a complete schematic sheet.
- **Hierarchical modules** -- Modules that declare a `ports` block, making them usable as instances inside other modules, just like parts.

Both use the same `module` keyword and the same internal syntax.

## Basic Syntax

A minimal module contains only an `instances` block and a `connections` block:

```
module LedDriver {
    instances {
        R1: Resistor(value: 330)
        D1: LED
        PWR: VCC
        GND1: GND
    }
    connections {
        PWR.pin -> R1.p1
        R1.p2 -> D1.a
        D1.k -> GND1.pin
    }
}
```

The general structure of a module is:

```
module ModuleName {
    stereotype: circuit  // Optional: render hint (circuit | block_diagram | flow_chart)
    ports { ... }        // Optional: for hierarchical modules
    style { ... }        // Optional: embedded styles
    instances { ... }    // Component instances
    connections { ... }  // Wire connections
    flow { ... }         // Optional: flow-chart edges
    nets { ... }         // Optional: named nets
}
```

All blocks except `instances` are optional -- a pure flow-chart module has no `connections { }` block at all. Blocks can appear in any order, but the conventional order shown above is recommended.

## Stereotype Hint

`stereotype:` is an optional one-liner placed at the top of a module that tells the renderer which diagram style to prefer. Allowed values are `circuit` (the default, for electrical schematics), `block_diagram`, and `flow_chart`. The hint never changes parse / IR / layout semantics -- it only biases visual defaults. See [DSL Block & Flow Diagrams](DSL-Block-Diagram) for the full surface, the `block()` / `flow_node()` primitives, and diagnostics `E_BD_001` – `E_BD_004`.

```
module PowerOnFlow {
    stereotype: flow_chart
    instances {
        START: flow_node(shape: start, label: "Power On")
        DONE:  flow_node(shape: end,   label: "Done")
    }
    flow {
        START -> DONE
    }
}
```

## Style Block

The `style` block lets you embed `.astyle`-compatible CSS-like rules directly inside a module. This eliminates the need for an external `.astyle` file, which is especially useful for Markdown embeds.

### Syntax

```
module MyCircuit {
    style {
        * {
            stroke_color: #333333;
        }
        Resistor {
            stroke_color: #0000ff;
        }
        #R1 {
            opacity: 0.6;
        }
    }
    instances { ... }
    connections { ... }
}
```

### Selectors

Three selector types are supported in module style blocks:

| Selector | Syntax | Description |
|----------|--------|-------------|
| Universal | `*` | Matches all components in the module |
| Type | `Resistor` | Matches all instances of a specific part type |
| ID | `#R1` | Matches a specific instance |

### Cascade Priority

Module styles take priority over external `.astyle` files for the same selector. See [Style Reference](Style-Reference) cascade order for details.

## Ports Block

The `ports` block declares the external interface of a module, turning it into a reusable sub-circuit. A module without ports is a top-level module and cannot be instantiated inside another module.

### Syntax

```
ports {
    port_name: electrical_type direction side.slot
}
```

Each port declaration has four components:

| Component | Description | Values |
|-----------|-------------|--------|
| `port_name` | Unique name for the port | snake_case or UPPER |
| `electrical_type` | Electrical classification | `passive`, `power`, `input`, `output`, `ground` |
| `direction` | Signal direction | `in`, `out`, `inout` |
| `side.slot` | Physical placement on the module boundary | `left.N`, `right.N`, `top.N`, `bottom.N` |

### Directions

- **`in`** -- Signal flows into the module (e.g., input pins, power supply)
- **`out`** -- Signal flows out of the module (e.g., output pins)
- **`inout`** -- Bidirectional signal (e.g., I2C data lines, passive connections)

### Side and Slot Placement

The `side.slot` value determines where the port appears on the module's boundary when it is rendered as a symbol. Slots use a 1-based index:

```
            top.1  top.2  top.3
            |      |      |
       +----+------+------+----+
       |                       |
left.1-+                       +-right.1
       |                       |
left.2-+                       +-right.2
       |                       |
       +----+------+------+----+
            |      |      |
         bottom.1 bottom.2 bottom.3
```

### Example

```
module Amplifier {
    ports {
        inp: passive in left.1
        out: passive out right.1
        vcc: power in top.1
        gnd: power in bottom.1
    }
    instances {
        Q1: NPN place: (5, 8)
        RC1: Resistor(value: 1k) place: Q1.c(0, -4)
        RE1: Resistor(value: 100) place: Q1.e(0, 4)
        RB1: Resistor(value: 47k) place: Q1.b(-4, 0)
    }
    connections {
        inp -> RB1.p1
        RB1.p2 -> Q1.b
        vcc -> RC1.p1
        RC1.p2 -> Q1.c
        Q1.e -> RE1.p1
        RE1.p2 -> gnd
        Q1.c -> out
    }
}
```

In the `connections` block, port names can be used directly as connection endpoints (e.g., `inp -> RB1.p1`). When the module is instantiated, these ports become the pins of the instance.

## Instances Block

The `instances` block creates named instances of parts (or other modules) within the current module.

### Basic Syntax

```
instances {
    INSTANCE_NAME: PartType
    INSTANCE_NAME: PartType(param: value, param2: value2)
}
```

- **`INSTANCE_NAME`** -- A unique name within the module (UPPER_SNAKE_CASE or PascalCase)
- **`PartType`** -- The part or module to instantiate (PascalCase)
- **Parameters** -- Override default parameter values inside parentheses

```
instances {
    R1: Resistor(value: 10k)
    C1: Capacitor(value: 100n)
    U1: OpAmp
    PWR: VCC
    GND1: GND
}
```

### Placement Hints

Placement hints control the position and orientation of each instance on the schematic grid. They are written as instance-level properties, **not** inside the parameter parentheses.

```
instances {
    Q1: NPN place: (5, 8)
    RC1: Resistor(value: 1k)
        place: Q1.c(0, -4)
        rot: 90
}
```

All placement hints are optional. When omitted, the layout engine determines position and orientation automatically.

#### `place: (x, y)` -- Absolute Placement

Positions the instance at grid coordinates `(x, y)`:

```
instances {
    Q1: NPN place: (5, 8)
    PWR: VCC place: (5, 1)
    GND1: GND place: (5, 15)
}
```

#### `place: Instance.pin(dx, dy)` -- Pin-Relative Placement

Positions the instance relative to another instance's pin, with an offset `(dx, dy)`:

```
instances {
    Q1: NPN place: (5, 8)
    RC1: Resistor place: Q1.c(0, -4)    // 4 grid units above Q1's collector
    R_BIAS: Resistor place: Q1.b(-2, 0) // 2 grid units left of Q1's base
}
```

This keeps related components visually close and maintains relative positions when the anchor instance moves.

#### `anchor: pin_name` -- Anchor Pin

By default, an instance is placed by its origin. The `anchor` hint changes which pin is used as the reference point for placement:

```
instances {
    R1: Resistor(value: 10k)
        place: (10, 5)
        anchor: p2     // p2 is placed at (10, 5), not the origin
}
```

#### `rot: degrees` -- Rotation

Rotates the instance by `0`, `90`, `180`, or `270` degrees (clockwise):

```
instances {
    R1: Resistor(value: 10k)
        place: (5, 5)
        rot: 90         // Rotated 90 degrees clockwise (vertical)
    R2: Resistor(value: 4.7k)
        place: (10, 5)
        rot: 270        // Rotated 270 degrees clockwise
}
```

#### `mirror: axis` -- Mirror

Mirrors (flips) the instance along an axis:

- `mirror: horizontal` -- Flip left-to-right
- `mirror: vertical` -- Flip top-to-bottom
- `mirror: both` -- Flip both axes (equivalent to 180-degree rotation with mirroring)

```
instances {
    Q1: PNP
        place: (5, 8)
        mirror: horizontal  // Flip horizontally for PNP convention
}
```

#### `nc:` -- No-Connect Suppression

Suppress DRC-E001 warnings for pins that are intentionally left unconnected.

```
instances {
    U1: MCU nc: [gpio5, gpio6]   // suppress for named pins only
    ANT1: Antenna nc: all        // suppress for every pin on this instance
}
```

`nc: all` suppresses all unconnected-pin warnings for the instance. `nc: [pin1, pin2]` takes a comma-separated list of pin names. The LSP offers pin-name completions inside the brackets when the part definition is in scope.

The renderer draws a **✗ mark** at the stub tip of every pin covered by `nc:` that has no wire connected. This visual marker makes intentional no-connects immediately visible on the schematic canvas.

#### `show_pin_labels:` -- Per-Instance Pin Label Visibility

Force every pin name label on the instance on or off, overriding the symbol template's `show_label` defaults.

```
instances {
    J1: Connector8 place: (0, 0)                          // template default (labels visible)
    J2: Connector8 place: (10, 0) show_pin_labels: false  // hide every pin name
    GND1: GndFlag place: (5, 5) show_pin_labels: true     // force the hidden gnd_flag label on
}
```

`show_pin_labels: false` is most useful for compact connector banks where the generic `pin_1` … `pin_N` text crowds the canvas. `show_pin_labels: true` is the escape hatch for symbols whose template hides labels by default.

The hint applies to every pin on the instance — the cascade is *instance hint > stylesheet `pin_labels:` > template default*. Per-pin visibility is intentionally not yet supported; if you need it, file an issue with your use case.

#### `pins: { canonical: alias, ... }` -- Per-Instance Pin Name Override

Rename pin names on a single instance without authoring a one-off `part`. The most common use case is giving a generic stdlib `Connector4` semantic labels (`vcc`, `gnd`, `tx`, `rx`) instead of `pin_1` … `pin_4`.

```
instances {
    J1: Connector4 place: (0, 0) pins: { pin_1: vcc, pin_2: gnd, pin_3: tx, pin_4: rx }
    J2: Connector8 place: (10, 0) pins: { pin_1: vcc_3v3, pin_2: gnd, pin_3: swdio, pin_4: swclk }
}
connections {
    J1.vcc -> Reg.out      // alias used in connection — resolves to pin_1
    J1.pin_2 -> Reg.gnd    // canonical name still valid for the same physical pin
}
```

Behaviour:

- **Body width** auto-expands from the longest *alias* on connectors and ICs, so the rendered body fits the new labels (e.g. `swdio` is wider than `pin_3`).
- **SVG labels** display the alias when one is set, the canonical name otherwise.
- **Connections** accept either form — `J1.vcc` and `J1.pin_1` both resolve to the same physical pin in routing and DRC.
- **Pad numbers** above the pin stub (`@N`) are unaffected — they always reflect the part's footprint pad numbering.

Order does not matter. Listing the same canonical pin twice keeps only the last entry. Aliases that happen to collide with another canonical pin name on the same part are not currently rejected — the alias wins for connection lookups, so avoid this configuration unless you intentionally want to "swap" pin names.

#### `style { ... }` -- Inline Styles

Apply style properties directly on an instance without using an external `.astyle` file. You can specify colors, line widths, opacity, and more. Inline styles have the highest cascade priority.

```
instances {
    R1: Resistor(value: 10k) style {
        stroke_color: #ff0000;
        stroke_width: 0.3mm;
    }
    R2: Resistor(value: 4.7k) style {
        opacity: 0.5;
    }
}
```

Property syntax is identical to `.astyle` files, with semicolons separating declarations. See [Style Reference](Style-Reference) for available properties.

In Markdown embeds (` ```aelm ` code blocks), external style files cannot be referenced, so inline styles are the only way to specify styles.

#### Combining Hints

Multiple hints can be combined on a single instance. Order does not matter:

```
instances {
    Q1: NPN place: (5, 8)
    RC1: Resistor(value: 1k)
        place: Q1.c(0, -4)
        rot: 90
        anchor: p1
    Q2: PNP
        place: (15, 8)
        rot: 180
        mirror: horizontal
    R1: Resistor(value: 10k)
        place: (10, 5)
        rot: 90
        style {
            stroke_color: #ff0000;
        }
}
```

## Connections Block

The `connections` block wires pins and ports together using the `->` operator:

```
connections {
    PWR.pin -> R1.p1
    R1.p2 -> Q1.c
    Q1.e -> GND1.pin
    port_name -> R1.p1     // Connect a module port
}
```

For the full connection syntax -- including chained connections, bus wiring, and net labels -- see [DSL Connections](DSL-Connections).

## Nets Block

The `nets` block declares named nets with optional electrical type classification. Named nets provide explicit labeling for important signals, making schematics more readable.

```
nets {
    vbus: power
    data_line: bidirectional
    clk: signal
}
```

### Net Names

Net names follow the same rules as identifiers (letter or `_` followed by alphanumeric / `_`), with one extension: a net name may begin with a `+` or `-` so authors can declare supply rails by their schematic-conventional names. The sigil is part of the name and is preserved verbatim through parse, IR, layout, and the rendered label:

```
nets {
    +5V:   power            // positive rail
    +3V3:  power
    -12V:  power            // negative rail
    VEE:   power
    AVDD:  power
    DGND:  ground
    AGND:  ground
}
```

Net taps reference the net name directly:

```
instances {
    V1: net +5V    place: U1.vcc(0, -3)
    V2: net -12V   place: U1.vee(0, 2)
    G1: net DGND   place: R1.p1(-2, 0)
}
```

Named nets can be referenced in the `connections` block to tie multiple pins to the same logical signal without drawing a direct wire between them:

```
module PowerDistribution {
    instances {
        REG1: Regulator place: (5, 5)
        C1: Capacitor(value: 100n) place: (10, 5)
        C2: Capacitor(value: 10u) place: (15, 5)
    }
    nets {
        vbus: power
    }
    connections {
        REG1.out -> vbus
        vbus -> C1.p1
        vbus -> C2.p1
    }
}
```

## Hierarchical Design

A module with a `ports` block can be instantiated inside another module, just like a part. This enables hierarchical circuit design where complex circuits are composed from simpler, reusable sub-circuits.

### Using a Module as an Instance

```
module Amplifier {
    ports {
        inp: passive in left.1
        out: passive out right.1
        vcc: power in top.1
        gnd: power in bottom.1
    }
    instances {
        Q1: NPN place: (5, 8)
        RC1: Resistor(value: 1k) place: Q1.c(0, -4)
        RB1: Resistor(value: 47k) place: Q1.b(-4, 0)
    }
    connections {
        inp -> RB1.p1
        RB1.p2 -> Q1.b
        vcc -> RC1.p1
        RC1.p2 -> Q1.c
        Q1.c -> out
    }
}

module MainBoard {
    instances {
        AMP1: Amplifier place: (5, 8)
        AMP2: Amplifier place: (15, 8)
        PWR: VCC place: (10, 1)
        GND1: GND place: (10, 20)
    }
    connections {
        PWR.pin -> AMP1.vcc
        PWR.pin -> AMP2.vcc
        AMP1.gnd -> GND1.pin
        AMP2.gnd -> GND1.pin
        AMP1.out -> AMP2.inp
    }
}
```

### Port-to-Pin Mapping

When a module is instantiated, its ports become the pins of the instance. In the example above, `AMP1.out` refers to the `out` port of the `Amplifier` module. The connection `AMP1.out -> AMP2.inp` wires the output of the first amplifier to the input of the second.

### Drill-Down in the Editor

In the VSCode editor, you can drill down into a module instance to view and edit its internal circuit. Double-clicking a hierarchical instance opens the sub-circuit in a new editor tab, showing the inner schematic with its own instances and connections.

## Complete Examples

### Example 1: Simple Flat Module (LED Driver)

A top-level module with no ports -- a complete, standalone circuit:

```
use std::passive::Resistor
use std::semiconductor::LED
use std::power::{VCC, GND}

module LedDriver {
    instances {
        R1: Resistor(value: 330) place: (5, 5) rot: 90
        D1: LED place: R1.p2(0, 3)
        PWR: VCC place: (5, 1)
        GND1: GND place: (5, 12)
    }
    connections {
        PWR.pin -> R1.p1
        R1.p2 -> D1.a
        D1.k -> GND1.pin
    }
}
```

### Example 2: Hierarchical Module (Amplifier as Sub-Circuit)

A reusable amplifier module used twice in a main board:

```
use std::passive::Resistor
use std::semiconductor::NPN
use std::power::{VCC, GND}

/// Common-emitter amplifier stage
module Amplifier {
    ports {
        inp: passive in left.1
        out: passive out right.1
        vcc: power in top.1
        gnd: power in bottom.1
    }
    instances {
        Q1: NPN place: (5, 8)
        RC1: Resistor(value: 1k)
            place: Q1.c(0, -4) rot: 90
        RE1: Resistor(value: 100)
            place: Q1.e(0, 4) rot: 90
        RB1: Resistor(value: 47k)
            place: Q1.b(-4, 0)
    }
    connections {
        inp -> RB1.p1
        RB1.p2 -> Q1.b
        vcc -> RC1.p1
        RC1.p2 -> Q1.c
        Q1.e -> RE1.p1
        RE1.p2 -> gnd
        Q1.c -> out
    }
}

/// Two-stage amplifier board
module MainBoard {
    instances {
        AMP1: Amplifier place: (5, 10)
        AMP2: Amplifier place: (20, 10)
        PWR: VCC place: (12, 1)
        GND1: GND place: (12, 20)
    }
    connections {
        PWR.pin -> AMP1.vcc
        PWR.pin -> AMP2.vcc
        AMP1.gnd -> GND1.pin
        AMP2.gnd -> GND1.pin
        AMP1.out -> AMP2.inp
    }
}
```

### Example 3: Module with Nets

Using named nets to distribute power and shared signals:

```
use std::passive::{Resistor, Capacitor}
use std::power::{VCC, GND}

module PoweredSensorArray {
    instances {
        REG1: Regulator place: (5, 5)
        C_IN: Capacitor(value: 10u) place: (2, 8)
        C_OUT: Capacitor(value: 100n) place: (8, 8)
        S1: TemperatureSensor place: (15, 5)
        S2: TemperatureSensor place: (15, 12)
        R_PULL: Resistor(value: 4.7k) place: (12, 2)
        GND1: GND place: (10, 18)
    }
    nets {
        v_reg: power
        sensor_bus: bidirectional
    }
    connections {
        REG1.out -> v_reg
        C_IN.p1 -> REG1.in
        C_IN.p2 -> GND1.pin
        C_OUT.p1 -> v_reg
        C_OUT.p2 -> GND1.pin
        v_reg -> S1.vcc
        v_reg -> S2.vcc
        v_reg -> R_PULL.p1
        R_PULL.p2 -> sensor_bus
        S1.data -> sensor_bus
        S2.data -> sensor_bus
        S1.gnd -> GND1.pin
        S2.gnd -> GND1.pin
    }
}
```

---

## See Also

- [DSL Overview](DSL-Overview) -- Language overview and file types
- [Getting Started](Getting-Started) -- Quick start guide
- [Part Definition](DSL-Part-Definition) -- Defining custom parts
- [Connections](DSL-Connections) -- Full connection syntax reference
- [Placement Hints](DSL-Placement-Hints) -- Detailed placement hint reference
