> 📖 [日本語版はこちら](ja-Stdlib-Symbols)

# Symbol Templates Catalog

## 1. Overview

Symbol templates define the **graphical representation** of electronic components on a schematic. Each template specifies:

- **Body shape** -- the outline drawn for the component (rectangle, triangle, zigzag, etc.)
- **Pin positions** -- where connection stubs appear, on an integer grid
- **Pin labels** -- the names displayed next to each pin

AELM provides **35 built-in symbol templates** covering passive components, semiconductors, active devices, parametric ICs/connectors, and power/ground flags.

> **Symbols vs. Parts** — a symbol is just the drawing. A [part](en-DSL-Part-Definition) is a named component that *uses* a symbol and adds electrical info (pin names, footprint, parameters). [`stdlib` parts](en-Stdlib-Parts) like `Resistor` and `OpAmp` are thin wrappers that pick a built-in symbol (`resistor`, `op_amp`) and declare the pins / footprints for it. Built-in symbols are baked into the AELM binary and are always available — you never need a `use` statement to reach them.

> Need a shape that isn't built in? Declare it inline with a `symbol {}` block — see [Custom Symbol Authoring](en-Symbol-Authoring).

## 2. How to Use

Reference a symbol template in your `part` definition with the `symbol:` property:

```
// Fixed template (no parameters)
part Resistor {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: resistor
}

// Parametric template
part ATmega328P {
    pins {
        PB0: bidirectional @1
        PB1: bidirectional @2
        // ... more pins
    }
    symbol: ic(left: 14, right: 14)
}
```

For parametric templates, pass arguments in parentheses after the template name.

## 3. Two-Terminal Components

Two-terminal components have two pins (typically `p1` on the left and `p2` on the right) with a horizontal body between them.

### `resistor`

Resistor symbol with a zigzag pattern.

```
part Resistor {
    params { value: Ohm = 10k }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: resistor
}
```

| Pin | Position | Description |
|-----|----------|-------------|
| p1  | Left     | Terminal 1  |
| p2  | Right    | Terminal 2  |

### `resistor_vertical`

Rectangular (box) body for generic two-terminal components.

```
part GenericTwoPin {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: resistor_vertical
}
```

### `capacitor`

Parallel plates symbol representing a non-polarized capacitor.

```
part Capacitor {
    params { value: Farad = 100n }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: capacitor
}
```

### `capacitor_polarized`

Polarized capacitor with a curved plate on the negative side.

```
part ElectrolyticCap {
    params { value: Farad = 47u }
    pins {
        p1: passive @1    // + (positive)
        p2: passive @2    // - (negative)
    }
    symbol: capacitor_polarized
}
```

| Pin | Position | Description       |
|-----|----------|-------------------|
| p1  | Left     | Positive terminal |
| p2  | Right    | Negative terminal |

### `inductor`

Coil (looped arcs) symbol.

```
part Inductor {
    params { value: Henry = 10u }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: inductor
}
```

### `fuse`

Rectangular box symbol representing a fuse.

```
part Fuse {
    params { rating: Ampere = 1 }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: fuse
}
```

### `ferrite_bead`

Filled rectangle symbol.

```
part FerriteBead {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: ferrite_bead
}
```

### `potentiometer`

Resistor body with an arrow (wiper) pointing from the bottom. Has 3 pins.

```
part Potentiometer {
    params { value: Ohm = 10k }
    pins {
        p1: passive @1
        p2: passive @2
        wiper: passive @3
    }
    symbol: potentiometer
}
```

| Pin   | Position | Description    |
|-------|----------|----------------|
| p1    | Left     | Terminal 1     |
| p2    | Right    | Terminal 2     |
| wiper | Bottom   | Wiper (slider) |

### `transformer`

Two coupled coils symbol with 4 pins.

```
part Transformer {
    params { ratio: Number = 1 }
    pins {
        pri1: passive @1
        pri2: passive @2
        sec1: passive @3
        sec2: passive @4
    }
    symbol: transformer
}
```

| Pin  | Position | Description        |
|------|----------|--------------------|
| pri1 | Left     | Primary winding 1  |
| pri2 | Left     | Primary winding 2  |
| sec1 | Right    | Secondary winding 1 |
| sec2 | Right    | Secondary winding 2 |

### `battery`

Battery symbol with long and short plates.

```
part Battery {
    params { voltage: Volt = 3.3 }
    pins {
        pos: passive @1
        neg: passive @2
    }
    symbol: battery
}
```

| Pin | Position | Description       |
|-----|----------|-------------------|
| pos | Left     | Positive terminal |
| neg | Right    | Negative terminal |

## 4. Diodes

Diode symbols share a triangle-and-bar shape with variations for different diode types. All have two pins: `a` (anode, left) and `k` (cathode, right).

### `diode`

Standard diode -- triangle pointing right with a vertical bar at the cathode.

```
part Diode {
    pins {
        a: passive @1    // Anode
        k: passive @2    // Cathode
    }
    symbol: diode
}
```

### `led`

Light-emitting diode -- standard diode shape with two small arrows (light rays) emanating from the junction.

```
part LED {
    params { color: String = "red" }
    pins {
        a: passive @1
        k: passive @2
    }
    symbol: led
}
```

### `zener`

Zener diode -- diode with a bent bar at the cathode (Z-shape ends).

```
part ZenerDiode {
    params { voltage: Volt = 3.3 }
    pins {
        a: passive @1
        k: passive @2
    }
    symbol: zener
}
```

### `schottky`

Schottky diode -- diode with a notched bar at the cathode (S-shaped ends).

```
part SchottkyDiode {
    pins {
        a: passive @1
        k: passive @2
    }
    symbol: schottky
}
```

### `tvs`

Transient voltage suppressor -- bidirectional diode symbol.

```
part TVS {
    params { voltage: Volt = 5 }
    pins {
        a: passive @1
        k: passive @2
    }
    symbol: tvs
}
```

## 5. Transistors

Transistor symbols come in BJT and MOSFET variants. BJTs have `b` (base), `c` (collector), `e` (emitter). MOSFETs have `g` (gate), `d` (drain), `s` (source).

### BJT -- Bipolar Junction Transistors

#### `transistor_npn`

NPN BJT with a circle body. Arrow on the emitter points **outward** (away from the base).

```
part NPN {
    pins {
        b: input @1       // Base
        c: output @2      // Collector
        e: output @3      // Emitter
    }
    symbol: transistor_npn
}
```

| Pin | Position   | Description |
|-----|------------|-------------|
| b   | Left       | Base        |
| c   | Up-right   | Collector   |
| e   | Down-right | Emitter     |

#### `transistor_pnp`

PNP BJT. Arrow on the emitter points **inward** (toward the base).

```
part PNP {
    pins {
        b: input @1
        c: output @2
        e: output @3
    }
    symbol: transistor_pnp
}
```

### MOSFET -- Metal-Oxide-Semiconductor FETs

MOSFETs are available in 4 variants combining channel type (N/P) and mode (enhancement/depletion).

#### `transistor_nmos`

Generic N-channel MOSFET.

```
part NMOS {
    pins {
        g: input @1       // Gate
        d: output @2      // Drain
        s: output @3      // Source
    }
    symbol: transistor_nmos
}
```

| Pin | Position   | Description |
|-----|------------|-------------|
| g   | Left       | Gate        |
| d   | Up-right   | Drain       |
| s   | Down-right | Source      |

#### `transistor_pmos`

P-channel MOSFET (inverted arrow direction).

```
part PMOS {
    pins {
        g: input @1
        d: output @2
        s: output @3
    }
    symbol: transistor_pmos
}
```

#### `transistor_nmos_enh` / `transistor_nmos_dep`

N-channel MOSFET with explicit mode:

- **Enhancement mode** (`_enh`): broken channel line (normally off)
- **Depletion mode** (`_dep`): solid channel line (normally on)

```
part NMOS_Enhancement {
    pins { g: input @1; d: output @2; s: output @3 }
    symbol: transistor_nmos_enh
}

part NMOS_Depletion {
    pins { g: input @1; d: output @2; s: output @3 }
    symbol: transistor_nmos_dep
}
```

#### `transistor_pmos_enh` / `transistor_pmos_dep`

P-channel MOSFET with explicit mode:

```
part PMOS_Enhancement {
    pins { g: input @1; d: output @2; s: output @3 }
    symbol: transistor_pmos_enh
}

part PMOS_Depletion {
    pins { g: input @1; d: output @2; s: output @3 }
    symbol: transistor_pmos_dep
}
```

## 6. Active Components

### `op_amp`

Operational amplifier -- triangular body with 5 pins.

```
part OpAmp {
    pins {
        inp: input @1      // Non-inverting input (+)
        inm: input @2      // Inverting input (-)
        out: output @3     // Output
        vcc: power @4      // Positive supply
        vee: power @5      // Negative supply
    }
    symbol: op_amp
}
```

| Pin | Position    | Description          |
|-----|-------------|----------------------|
| inp | Left-top    | Non-inverting input (+) |
| inm | Left-bottom | Inverting input (-)  |
| out | Right       | Output               |
| vcc | Top         | Positive supply      |
| vee | Bottom      | Negative supply      |

### `op_amp_signal`

Signal-only op-amp gate (#138). Same right-pointing triangle body as `op_amp` but with only the 3 signal pins (INP/INM/OUT) — no VCC/VEE stubs. Designed for the `units { A + B + PWR }` pattern on multi-gate op-amp ICs where the supply pins live on a dedicated power block (`op_amp_power`).

| Pin | Position    | Description             |
|-----|-------------|-------------------------|
| INP | Left-top    | Non-inverting input (+) |
| INM | Left-bottom | Inverting input (-)     |
| OUT | Right       | Output                  |

### `op_amp_power`

Dedicated power block (#138) for a multi-unit op-amp IC. Rendered as a small rectangle with VCC on top and VEE on bottom. Paired with two or more `op_amp_signal` gates in the same package (e.g. LM358 → `U1A + U1B + U1_PWR`).

| Pin | Position | Description           |
|-----|----------|-----------------------|
| VCC | Top      | Positive supply       |
| VEE | Bottom   | Negative supply       |

### `crystal`

Crystal oscillator -- rectangular body with flanking plates.

```
part Crystal {
    params { frequency: Hertz = 16M }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: crystal
}
```

### `regulator_3pin`

Three-pin linear voltage regulator (e.g., LM7805).

```
part VoltageRegulator {
    params { voltage: Volt = 3.3 }
    pins {
        in: input @1
        out: output @2
        gnd: power @3
    }
    symbol: regulator_3pin
}
```

| Pin | Position | Description |
|-----|----------|-------------|
| in  | Left     | Input       |
| out | Right    | Output      |
| gnd | Bottom   | Ground      |

## 7. Parametric: IC

The `ic()` template generates a rectangular IC body with pins distributed across 2 or 4 sides. The body auto-sizes based on pin count and label width.

### Syntax Variants

```
// Two-side: explicit left/right counts
symbol: ic(left: 8, right: 8)

// Auto-distribute N pins across 2 sides
symbol: ic(pins: 16)

// Auto-distribute across M sides (2 or 4)
symbol: ic(pins: 28, sides: 4)

// Four-side: explicit counts per side
symbol: ic(left: 8, right: 8, top: 4, bottom: 4)
```

### Auto-Sizing Behavior

- **Body height** adjusts to fit the side with the most pins
- **Body width** adjusts based on the longest pin label text
- **Pin positions** are placed on integer grid coordinates
- **Body edges** are on half-grid (0.5 offset) so wires terminate cleanly
- **Pin labels** are displayed inside the body

### DIP Pin Numbering

IC pins follow **counter-clockwise DIP convention**:

1. Top-left to bottom-left (left side, top to bottom)
2. Bottom-right to top-right (right side, bottom to top)

### Example: 8-Pin Microcontroller

```
part ATtiny85 {
    pins {
        PB5: bidirectional @1
        PB3: bidirectional @2
        PB4: bidirectional @3
        GND: power @4
        PB0: bidirectional @5
        PB1: bidirectional @6
        PB2: bidirectional @7
        VCC: power @8
    }
    symbol: ic(left: 4, right: 4)
}
```

### Example: 4-Side IC

```
part STM32F103 {
    pins {
        PA0: bidirectional @1
        PA1: bidirectional @2
        // ... many more pins
    }
    symbol: ic(left: 12, right: 12, top: 6, bottom: 6)
}
```

## 8. Parametric: Connector

The `connector()` template generates a rectangular body with hollow circles at each pin position.

### Syntax Variants

```
// Single-side: N pins on the left
symbol: connector(count: 6)

// Auto two-side distribution
symbol: connector(count: 10, sides: 2)

// Explicit two-side
symbol: connector(left: 4, right: 4)
```

### Numbering Modes

| Mode  | Description                              | Pattern                    |
|-------|------------------------------------------|----------------------------|
| `dip` | DIP pattern (default)                    | 1..N/2 left, rest right    |
| `alt` | Alternating: odds left, evens right      | 1,3,5 left; 2,4,6 right   |

```
// DIP numbering (default)
part USBConnector {
    pins {
        VBUS: power @1
        DM: bidirectional @2
        DP: bidirectional @3
        GND: power @4
    }
    symbol: connector(count: 4, numbering: "dip")
}

// Alternating numbering
part PinHeader {
    pins {
        p1: passive @1
        p2: passive @2
        p3: passive @3
        p4: passive @4
        p5: passive @5
        p6: passive @6
    }
    symbol: connector(count: 6, numbering: "alt")
}
```

### Example: 2x10 Pin Header

```
part PinHeader2x10 {
    pins {
        p1: passive @1
        p2: passive @2
        // ... p3 through p19
        p20: passive @20
    }
    symbol: connector(count: 20, sides: 2)
}
```

## 9. Power and Ground Flags

Power and ground flags are special single-pin symbols used to label power nets. They are placed on the schematic to indicate supply connections without drawing long wires.

### Power Symbols

> :bulb: **From v0.3.1** the recommended way to drop multiple power / GND
> markers across a schematic is via the `<id>: net <NetName>` *net-tap*
> form (see [DSL Connections — Net Taps](DSL-Connections#net-taps--shared-power--gnd-symbols)).
> Power-symbol parts (`PWR`, `GND`, `GNDTriangle`, ...) shipped in
> `power.alib` continue to work, but each tap on a single declared net
> renders the *net name* on the schematic instead of the local instance
> ID — eliminating the `GND1` / `GND2` / `GND3` label pollution.

#### `power_flag`

T-bar power symbol with pin at the bottom.

```
part VCC {
    pins { pin: power @1 }
    symbol: power_flag
}
```

#### `power_arrow`

Downward arrow power symbol with pin at the bottom.

```
part VDD {
    pins { pin: power @1 }
    symbol: power_arrow
}
```

### Ground Symbols

All ground symbols have a single pin at the top.

#### `gnd_flag`

Signal ground -- three horizontal lines of decreasing width.

```
part GND {
    pins { pin: power @1 }
    symbol: gnd_flag
}
```

#### `gnd_triangle`

Chassis ground -- filled triangle pointing down.

```
part CHASSIS_GND {
    pins { pin: power @1 }
    symbol: gnd_triangle
}
```

#### `gnd_earth`

Earth ground -- horizontal lines with diagonal hatch marks.

```
part EARTH {
    pins { pin: power @1 }
    symbol: gnd_earth
}
```

#### `gnd_protective`

Protective earth -- earth ground enclosed in a circle.

```
part PE {
    pins { pin: power @1 }
    symbol: gnd_protective
}
```

### Signal Labels

Signal connection labels indicate signal direction on nets. When a net is
declared with an electrical type (`input`, `output`, `bidirectional`,
`passive`), the corresponding signal label symbol is used automatically
as the default flag shape. You can also specify them explicitly via
`symbol:` in a `nets {}` block or per-tap override.

Available in `stdlib/parts/signal.alib`.

#### `signal_label_input`

Pentagonal flag with tip pointing toward the pin — marks an input signal.

```
nets {
    Vin: input { symbol: signal_label_input }
}
```

#### `signal_label_output`

Pentagonal flag with tip pointing away from the pin — marks an output signal.

```
nets {
    Vout: output { symbol: signal_label_output }
}
```

#### `signal_label_bidir`

Hexagonal double-arrow shape — marks a bidirectional signal.

```
nets {
    SDA: bidirectional { symbol: signal_label_bidir }
}
```

#### `signal_label_tristate`

Diamond shape — marks a tri-state signal. Use with `output` electrical type
and explicit `symbol:` override.

```
nets {
    DATA: output { symbol: signal_label_tristate }
}
```

#### `signal_label_passive`

Rectangle shape — marks a passive / relay label.

```
nets {
    MID: passive { symbol: signal_label_passive }
}
```

## 10. Design Conventions

### Grid Alignment

- **Pin positions** are placed on **integer grid** coordinates (e.g., 0, 1, 2, ...)
- **Body edges** are on **half-grid** (0.5 offset), so that wire stubs from pins terminate cleanly at the body boundary
- **Pin stub length** defaults to **1.0 grid unit** (equivalent to 2.54 mm)

### Pin Direction Convention

Pin direction is defined as **inward** -- pointing toward the component body. This means the direction value represents the side of the body where the pin connects, not the direction the stub extends outward.

### DIP Pin Numbering Convention

DIP (Dual In-line Package) numbering follows the **counter-clockwise** convention:

1. Start at top-left (pin 1)
2. Count down the left side
3. Continue at the bottom-right
4. Count up the right side

## 11. Quick Reference Table

| # | Template | Category | Pins | Parametric |
|---|----------|----------|------|------------|
| 1 | `resistor` | Two-Terminal | 2 | No |
| 2 | `resistor_vertical` | Two-Terminal | 2 | No |
| 3 | `capacitor` | Two-Terminal | 2 | No |
| 4 | `capacitor_polarized` | Two-Terminal | 2 | No |
| 5 | `inductor` | Two-Terminal | 2 | No |
| 6 | `fuse` | Two-Terminal | 2 | No |
| 7 | `ferrite_bead` | Two-Terminal | 2 | No |
| 8 | `potentiometer` | Two-Terminal | 3 | No |
| 9 | `transformer` | Two-Terminal | 4 | No |
| 10 | `battery` | Two-Terminal | 2 | No |
| 11 | `diode` | Diode | 2 | No |
| 12 | `led` | Diode | 2 | No |
| 13 | `zener` | Diode | 2 | No |
| 14 | `schottky` | Diode | 2 | No |
| 15 | `tvs` | Diode | 2 | No |
| 16 | `transistor_npn` | Transistor | 3 | No |
| 17 | `transistor_pnp` | Transistor | 3 | No |
| 18 | `transistor_nmos` | Transistor | 3 | No |
| 19 | `transistor_pmos` | Transistor | 3 | No |
| 20 | `transistor_nmos_enh` | Transistor | 3 | No |
| 21 | `transistor_nmos_dep` | Transistor | 3 | No |
| 22 | `transistor_pmos_enh` | Transistor | 3 | No |
| 23 | `transistor_pmos_dep` | Transistor | 3 | No |
| 24 | `op_amp` | Active | 5 | No |
| 25 | `op_amp_signal` | Active | 3 | No |
| 26 | `op_amp_power` | Active | 2 | No |
| 27 | `crystal` | Active | 2 | No |
| 28 | `regulator_3pin` | Active | 3 | No |
| 29 | `ic(...)` | Parametric | N | Yes |
| 30 | `connector(...)` | Parametric | N | Yes |
| 31 | `power_flag` | Power/Ground | 1 | No |
| 32 | `power_arrow` | Power/Ground | 1 | No |
| 33 | `gnd_flag` | Power/Ground | 1 | No |
| 34 | `gnd_triangle` | Power/Ground | 1 | No |
| 35 | `gnd_earth` | Power/Ground | 1 | No |
| 36 | `gnd_protective` | Power/Ground | 1 | No |
| 37 | `signal_label_input` | Signal Label | 1 | No |
| 38 | `signal_label_output` | Signal Label | 1 | No |
| 39 | `signal_label_bidir` | Signal Label | 1 | No |
| 40 | `signal_label_tristate` | Signal Label | 1 | No |
| 41 | `signal_label_passive` | Signal Label | 1 | No |

---

## 12. Block & Flow Diagram Symbols

AELM ships 29 additional built-in symbols dedicated to **block diagrams** and **flow charts**. They are consumed via the `block(shape: ...)` and `flow_node(shape: ...)` primitives — see [DSL Block & Flow Diagrams](en-DSL-Block-Diagram) for the full DSL surface.

Shared conventions:

- **Pin-less by default.** Every symbol in this section draws a body only; the sole exception is `antenna`, which exposes a single upward `feed` pin.
- **Shape name used in the DSL.** Where the built-in symbol name is `block_rect`, the `block(shape: ...)` primitive accepts it without the `block_` prefix (`shape: rect`). The table below gives both spellings.
- **Label is optional but encouraged.** Every `block(...)` / `flow_node(...)` takes an optional `label:` string literal rendered inside the shape.

### 12.1 Block Diagram Symbols

Nineteen symbols covering abstract shapes, stereotypical components, and signal sources.

#### 12.1.1 Basic Shapes

The six fundamental blocks are plain geometric containers — use them when no stronger semantic match applies.

| Symbol name              | `shape:` value       | Rendered body                        |
|--------------------------|----------------------|--------------------------------------|
| `block_rect`             | `rect`               | Rectangle                            |
| `block_rounded_rect`     | `rounded_rect`       | Rounded rectangle                    |
| `block_circle`           | `circle`             | Circle                               |
| `block_hexagon`          | `hexagon`            | Regular hexagon                      |
| `block_cloud`            | `cloud`              | Bumpy cloud outline                  |
| `block_parallelogram`    | `parallelogram`      | Slanted parallelogram                |

```aelm
module Shapes {
    stereotype: block_diagram

    instances {
        A: block(shape: rect,          label: "Input")
        B: block(shape: rounded_rect,  label: "Buffer")
        C: block(shape: circle,        label: "Mixer")
        D: block(shape: hexagon,       label: "Bus")
        E: block(shape: cloud,         label: "Cloud")
        F: block(shape: parallelogram, label: "Data")
    }
}
```

#### 12.1.1-ter Frameless Variant (`block_none`)

`block_none` (`shape: none`) draws no border and no label frame — it is a
purely visual grouping wrapper for `block() { instances { ... } }` nesting
(§6.2.1 of [BD-Block-Diagram](en-DSL-Block-Diagram)), used when a set of
instances should be visually clustered (e.g. a decoupling-capacitor bank)
without being a drilldown target. It participates in `BLOCK_SHAPE_VOCABULARY`
like any other shape, but skips both border and label rendering; a
`shape: none` block with no `label:` given draws nothing extra at all.

| Symbol name  | `shape:` value | Rendered body                          |
|--------------|----------------|-----------------------------------------|
| `block_none` | `none`         | No border, no label — children only     |

```aelm
CLUSTER: block(shape: none) {
    instances {
        C1: Capacitor(value: 100n) place: (0, 0)
        C2: Capacitor(value: 100n) place: (10, 0)
    }
}
```

#### 12.1.1-bis Edge Connector (`connector_edge`)

`connector_edge` is the simplified glyph drawn for a connector exposed on a block boundary (see [DSL Block & Flow Diagrams §2.7](en-DSL-Block-Diagram#27-exposed-connectors-connectors-)). You do **not** instantiate it directly with `block(shape: ...)`; it is emitted automatically for each `connector(...)` that carries an `expose { edge:, pos: }` inside a `block() { connectors { } }`.

| Symbol name      | Rendered body                                                  |
|------------------|----------------------------------------------------------------|
| `connector_edge` | Half-circle bump (outward) + short inward tab; no signal pins  |

- The bump points **outward** from the exposed edge; the connector `tag`/`label` is drawn **inside** the block.
- The glyph rotates with the edge it sits on (`left` / `right` / `top` / `bottom`); a single connection pin points inward.

#### 12.1.2 Stereotyped Shapes

Nine shapes carry a conventional meaning from UML / network / hardware diagrams.

| Symbol name        | `shape:` value     | Visual cue                                         |
|--------------------|--------------------|----------------------------------------------------|
| `actor`            | `actor`            | Stick figure — external user / agent               |
| `database`         | `database`         | Horizontal cylinder — data store                   |
| `cylinder`         | `cylinder`         | Vertical cylinder — generic storage                |
| `queue`            | `queue`            | Rectangle with right semicircle — FIFO / queue     |
| `antenna`          | `antenna`          | Triangle topped with radiating waves               |
| `display_monitor`  | `display_monitor`  | Rounded rectangle on a stand — display / HMI       |
| `sensor`           | `sensor`           | Hexagon with sensor glyph — physical sensor        |
| `server`           | `server`           | Rectangle with horizontal stripes — compute node   |
| `storage_disk`     | `storage_disk`     | Cylinder with diagonal stripe — spinning media     |

`antenna` carries a single upward-pointing `feed` pin. Use it when the RF feed needs to connect to a real electrical net:

```aelm
part RfFrontEnd {
    pins { feed: passive @1 }
    symbol: antenna
}
```

All other stereotyped symbols are pin-less and participate in the diagram through bundle ports (see [Port Bundles](en-DSL-Port-Bundle)) or `flow { }` edges.

#### 12.1.3 Signal Sources

Four shapes represent signal / clock / noise generators typically drawn at the top of an analog or RF block diagram.

| Symbol name         | `shape:` value       | Visual cue                                        |
|---------------------|----------------------|---------------------------------------------------|
| `oscillator_block`  | `oscillator_block`   | Rectangle with a small sine-wave glyph            |
| `signal_generator`  | `signal_generator`   | Rectangle with a generic waveform glyph           |
| `clock_source`      | `clock_source`       | Rectangle with a square-wave glyph                |
| `noise_source`      | `noise_source`       | Rectangle with a dense random-line glyph          |

```aelm
module AnalogFrontEnd {
    stereotype: block_diagram

    instances {
        XTAL:  block(shape: oscillator_block, label: "10 MHz XO")
        SWEEP: block(shape: signal_generator, label: "Sweep Gen")
        CLK:   block(shape: clock_source,     label: "Sys Clock")
        NOISE: block(shape: noise_source,     label: "Dither")
    }
}
```

All block symbols are also exhibited together in `examples/block_symbol_gallery.aelm` in the repository.

#### 12.1.4 Functional Shapes

Two shapes with built-in implicit pins for analog/control block diagrams.

| Symbol name     | `shape:` value   | Implicit pins                           | Visual cue                                       |
|-----------------|------------------|-----------------------------------------|--------------------------------------------------|
| `opamp`         | `opamp`          | `in_pos`, `in_neg`, `out`               | Right-pointing triangle (op-amp symbol)           |
| `sum_junction`  | `sum_junction`   | `in_left`, `in_top`, `in_bottom`, `out` | Small circle with a sigma (Σ) glyph              |

`opamp` draws a right-pointing triangle body (4 × 4 grid units). The three implicit pins are placed automatically: `in_pos` and `in_neg` on the left edge, `out` on the right vertex. Connect them from `connections {}` without declaring `ports {}`.

`sum_junction` draws a circle (radius 1 grid unit) with a Σ glyph and four implicit pins on the cardinal directions: `in_left`, `in_top`, `in_bottom` (inputs) and `out` (right, output).

```aelm
module FeedbackLoop {
    stereotype: block_diagram

    instances {
        SUM:  block(shape: sum_junction, label: "Σ")  place: (10, 20)
        AMP:  block(shape: opamp,        label: "G")  place: (20, 20)
        FILT: block(shape: rect,         label: "H")  place: (20, 30)
    }

    connections {
        SUM.out       -- AMP.in_pos
        AMP.out       -- FILT.in
        FILT.out      -- SUM.in_bottom
    }
}
```

#### 12.1.5 Supply Shapes

Two fixed-size shapes for power and ground rails in block diagrams. Each carries a single implicit pin.

| Symbol name | `shape:` value | Implicit pin | Visual cue                                |
|-------------|----------------|--------------|-------------------------------------------|
| `gnd`       | `gnd`          | `top`        | Stem with three shortening horizontal bars |
| `power`     | `power`        | `bottom`     | Upward stem topped by a horizontal bar     |

```aelm
instances {
    VCC: block(shape: power, label: "3V3") place: (10, 5)
    GND: block(shape: gnd,   label: "GND") place: (10, 35)
}
```

### 12.2 Flow-Chart Symbols

Ten flow-chart primitives instantiated with `flow_node(shape: ...)`. All are pin-less and connected via `flow { A -> B }` edges — see [DSL Block & Flow Diagrams §3](en-DSL-Block-Diagram#3-the-flow_node-primitive-and-flow-block).

#### 12.2.1 Terminators

| Symbol name  | `shape:` value | Visual cue                            |
|--------------|----------------|---------------------------------------|
| `flow_start` | `start`        | Filled "stadium" (rounded ends) — start|
| `flow_end`   | `end`          | Outlined "stadium" — end              |

#### 12.2.2 Processes and Branches

| Symbol name        | `shape:` value  | Meaning                                                     |
|--------------------|-----------------|-------------------------------------------------------------|
| `flow_process`     | `process`       | Rectangle — a regular action / step                         |
| `flow_decision`    | `decision`      | Diamond — conditional branch (usually with `->{yes}`/`->{no}`) |
| `flow_io`          | `io`            | Parallelogram — input / output                              |
| `flow_subprocess`  | `subprocess`    | Rectangle with inner rails — predefined sub-routine         |
| `flow_connector`   | `connector`     | Small circle — off-page / cross-page connector              |
| `flow_document`    | `document`      | Rectangle with wavy bottom — document / report output       |
| `flow_delay`       | `delay`         | D shape — timed delay                                       |
| `flow_manual`      | `manual`        | Trapezoid with short top — manual operation                 |

End-to-end example (also available at `examples/flow-chart-power-on.aelm`):

```aelm
module PowerOnFlow {
    stereotype: flow_chart

    instances {
        START:    flow_node(shape: start,      label: "Power On")
        SELFTEST: flow_node(shape: process,    label: "Self-Test")
        OK:       flow_node(shape: decision,   label: "Pass?")
        LOAD:     flow_node(shape: subprocess, label: "Load Firmware")
        LOGERR:   flow_node(shape: document,   label: "Log Error")
        WAIT:     flow_node(shape: delay,      label: "Wait 5s")
        RUN:      flow_node(shape: io,         label: "Run User App")
        DONE:     flow_node(shape: end,        label: "Done")
    }

    flow {
        START -> SELFTEST -> OK
        OK ->{yes} LOAD -> RUN -> DONE
        OK ->{no}  LOGERR -> WAIT -> SELFTEST
    }
}
```

### 12.3 Diagnostics

Using a block shape on `flow_node()` (or vice versa), or omitting `shape:` altogether, raises `E_BD_003` / `E_BD_004`. See [DSL Block & Flow Diagrams §6](en-DSL-Block-Diagram#6-diagnostics-e_bd_001--e_bd_004).

### 12.4 See Also

- [DSL Block & Flow Diagrams](en-DSL-Block-Diagram) — DSL syntax for `block()` / `flow_node()`
- [Port Bundles](en-DSL-Port-Bundle) — adding pins to a `block()` stub via bundle ports
- [Circuit Patterns](en-Circuit-Patterns) — runnable block-diagram and flow-chart patterns
- [Custom Symbol Authoring](en-Symbol-Authoring) — how to add your own block shape

## 13. Phase 4.5 Stdlib Additions

The following 32 templates were added in Aelm 0.2.0 to cover measurement instruments (#158), ideal sources (#157), and ideal elements / transducers / antennas (#159). All land their pin tips on the integer grid and ship with rotation-aware label anchors. See the runnable example galleries `examples/measurement-gallery.aelm`, `examples/sources-gallery.aelm`, and `examples/transducer-gallery.aelm`.


### 13.1 Measurement Instruments (#158)

Five instrument templates for inspecting a circuit non-invasively.

#### `voltmeter`

Circle with `V` inside; two terminals for parallel insertion across the device under test.

| Pin | Position | Description |
|-----|----------|-------------|
| `p1` | Left | Probe input |
| `p2` | Right | Probe input |

#### `ammeter`

Circle with `A` inside; two terminals for series insertion in the current path.

| Pin | Position | Description |
|-----|----------|-------------|
| `p1` | Left | Series in |
| `p2` | Right | Series out |

#### `ohmmeter`

Circle with `Ω` inside; two terminals for resistance measurement.

| Pin | Position | Description |
|-----|----------|-------------|
| `p1` | Left | Probe |
| `p2` | Right | Probe |

#### `oscilloscope_probe`

Asymmetric probe handle with a filled triangular tip and a ground clip stub.

| Pin | Position | Description |
|-----|----------|-------------|
| `tip` | Top | Signal tip |
| `gnd` | Side | Ground clip |

#### `test_point`

Single filled dot indicating a measurement-access point on the board.

| Pin | Position | Description |
|-----|----------|-------------|
| `probe` | Down | Test access |

#### `dmm`

Front-panel rectangular digital multimeter with an LCD readout. Distinct from the textbook circle-with-V `voltmeter` so tutorial schematics can show "real bench-top instrument" instead of "ideal voltmeter". Two probe jacks on the bottom edge, labelled `+` and `−` next to the pins so the polarity reads at a glance.

| Pin | Position    | Description                |
|-----|-------------|----------------------------|
| `hi`| Bottom-left (+ jack) | Signal probe (V / Ω)       |
| `lo`| Bottom-right (− jack)| Common probe (COM / GND)   |


### 13.2 Independent Sources (#157)

Four ideal independent sources — DC / AC, voltage / current.

#### `voltage_source_dc`

Circle with `+` / `−` markers indicating an ideal independent DC voltage source.

| Pin | Position | Description |
|-----|----------|-------------|
| `p_pos` | Top (+) | Positive terminal |
| `p_neg` | Bottom (−) | Negative terminal |

#### `voltage_source_ac`

Circle containing a smooth sine wave indicating an independent AC voltage source.

| Pin | Position | Description |
|-----|----------|-------------|
| `p1` | Top | Terminal 1 |
| `p2` | Bottom | Terminal 2 |

#### `current_source_dc`

Circle with an upward filled arrow indicating an independent DC current source.

| Pin | Position | Description |
|-----|----------|-------------|
| `p_in` | Bottom (tail) | Current entry |
| `p_out` | Top (head) | Current exit |

#### `current_source_ac`

Circle with sine wave plus a small directional arrow — independent AC current source.

| Pin | Position | Description |
|-----|----------|-------------|
| `p_in` | Bottom | Current entry |
| `p_out` | Top | Current exit |


### 13.3 Dependent (Controlled) Sources (#157)

Four 4-terminal controlled sources rendered as diamonds with a `V` or `I` glyph.

#### `vcvs`

Diamond body with `V` inside — Voltage-Controlled Voltage Source. 4 terminals: 2 control + 2 output.

| Pin | Position | Description |
|-----|----------|-------------|
| `ctrl_p` | Left top | Control + |
| `ctrl_n` | Left bottom | Control − |
| `out_p` | Right top | Output + |
| `out_n` | Right bottom | Output − |

#### `vccs`

Diamond body with `I` inside — Voltage-Controlled Current Source.

| Pin | Position | Description |
|-----|----------|-------------|
| `ctrl_p` | Left top | Control + |
| `ctrl_n` | Left bottom | Control − |
| `out_p` | Right top | Output + |
| `out_n` | Right bottom | Output − |

#### `ccvs`

Diamond body with `V` inside — Current-Controlled Voltage Source.

| Pin | Position | Description |
|-----|----------|-------------|
| `ctrl_p` | Left top | Control + |
| `ctrl_n` | Left bottom | Control − |
| `out_p` | Right top | Output + |
| `out_n` | Right bottom | Output − |

#### `cccs`

Diamond body with `I` inside — Current-Controlled Current Source.

| Pin | Position | Description |
|-----|----------|-------------|
| `ctrl_p` | Left top | Control + |
| `ctrl_n` | Left bottom | Control − |
| `out_p` | Right top | Output + |
| `out_n` | Right bottom | Output − |


### 13.4 Switches and Relays (#159)

Mechanical switches plus a relay coil + contact pair.

#### `switch_spst`

Single-Pole Single-Throw switch — open arm between two contact dots.

| Pin | Position | Description |
|-----|----------|-------------|
| `p1` | Left | Pole |
| `p2` | Right | Throw |

#### `switch_spdt`

Single-Pole Double-Throw — common contact selectable to NO or NC.

| Pin | Position | Description |
|-----|----------|-------------|
| `common` | Left | Common pole |
| `no` | Right top | Normally Open |
| `nc` | Right bottom | Normally Closed |

#### `switch_dpdt`

Double-Pole Double-Throw — two ganged SPDT decks linked by a dashed coupling line.

| Pin | Position | Description |
|-----|----------|-------------|
| `a_common` | Left top | Deck A common |
| `a_no` | Right top | Deck A NO |
| `a_nc` | Right (mid) | Deck A NC |
| `b_common` | Left bottom | Deck B common |
| `b_no` | Right (mid-low) | Deck B NO |
| `b_nc` | Right bottom | Deck B NC |

#### `relay_coil`

Rectangle with hatched winding — the coil half of a relay.

| Pin | Position | Description |
|-----|----------|-------------|
| `a` | Top | Coil terminal |
| `b` | Bottom | Coil terminal |

#### `relay_contact`

SPDT-style contact with a marker indicating coil coupling.

| Pin | Position | Description |
|-----|----------|-------------|
| `common` | Left | Common pole |
| `no` | Right top | Normally Open |
| `nc` | Right bottom | Normally Closed |


### 13.5 Optical (#159)

Photodiode, phototransistor, and 4-terminal optocoupler.

#### `photodiode`

Diode triangle + cathode bar with two incoming-light arrows.

| Pin | Position | Description |
|-----|----------|-------------|
| `a` | Left | Anode |
| `k` | Right | Cathode |

#### `phototransistor`

NPN-style body without a base lead — light replaces base current. Two incoming-light arrows pointing at an internal base bar.

| Pin | Position | Description |
|-----|----------|-------------|
| `c` | Top | Collector |
| `e` | Bottom | Emitter |

#### `optocoupler`

4 × 3 isolation box containing an LED on the left and a phototransistor on the right, coupled by horizontal light arrows.

| Pin | Position | Description |
|-----|----------|-------------|
| `a` | Left top | LED anode |
| `k` | Left bottom | LED cathode |
| `c` | Right top | BJT collector |
| `e` | Right bottom | BJT emitter |


### 13.6 Thermal (#159)

NTC / PTC thermistors plus a thermocouple junction.

#### `thermistor_ntc`

Resistor body with a diagonal arrow and `−t°` annotation — Negative Temperature Coefficient thermistor.

| Pin | Position | Description |
|-----|----------|-------------|
| `p1` | Left | Terminal |
| `p2` | Right | Terminal |

#### `thermistor_ptc`

Resistor body with a diagonal arrow and `+t°` annotation — Positive Temperature Coefficient thermistor.

| Pin | Position | Description |
|-----|----------|-------------|
| `p1` | Left | Terminal |
| `p2` | Right | Terminal |

#### `thermocouple`

Two dissimilar wires meeting at a junction bead, drawn as a left-facing 1-grid V.

| Pin | Position | Description |
|-----|----------|-------------|
| `p1` | Left top | Wire A |
| `p2` | Left bottom | Wire B |


### 13.7 Electromechanical and Acoustic Transducers (#159)

Motors, speaker, buzzer, microphone.

#### `motor_dc`

Circle with `M` inside plus two DC bars below — DC motor.

| Pin | Position | Description |
|-----|----------|-------------|
| `p1` | Left | Terminal |
| `p2` | Right | Terminal |

#### `motor_ac`

Circle with `M` inside plus a sine wave below — AC motor.

| Pin | Position | Description |
|-----|----------|-------------|
| `p1` | Left | Terminal |
| `p2` | Right | Terminal |

#### `speaker`

Rectangle attached to a horn shape — loudspeaker / driver.

| Pin | Position | Description |
|-----|----------|-------------|
| `p1` | Left | Voice-coil terminal |
| `p2` | Right | Voice-coil terminal |

#### `buzzer`

Semicircular bell shell with a flat baseline — passive piezo buzzer.

| Pin | Position | Description |
|-----|----------|-------------|
| `p1` | Left | Drive terminal |
| `p2` | Right | Drive terminal |

#### `microphone`

Circle containing a vertical diaphragm bar.

| Pin | Position | Description |
|-----|----------|-------------|
| `p1` | Left | Element terminal |
| `p2` | Right | Element terminal |


### 13.8 Antennas (#159)

Schematic-level antennas (distinct from the block-diagram `antenna` stereotype).

#### `antenna_monopole`

Vertical mast with a small radiating-tip stub at the top and a single feed at the bottom.

| Pin | Position | Description |
|-----|----------|-------------|
| `feed` | Bottom | Single feed |

#### `antenna_dipole`

Two horizontal arms separated by a balanced feed gap — dipole.

| Pin | Position | Description |
|-----|----------|-------------|
| `feed_p` | Bottom-left | Balanced feed + |
| `feed_n` | Bottom-right | Balanced feed − |

#### `antenna_loop`

Closed circular conductor with two feed terminals at the bottom — loop antenna.

| Pin | Position | Description |
|-----|----------|-------------|
| `p1` | Bottom-left | Feed terminal |
| `p2` | Bottom-right | Feed terminal |

