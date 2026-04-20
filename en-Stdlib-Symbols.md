> 📖 [日本語版はこちら](ja-Stdlib-Symbols)

# Symbol Templates Catalog

## 1. Overview

Symbol templates define the **graphical representation** of electronic components on a schematic. Each template specifies:

- **Body shape** -- the outline drawn for the component (rectangle, triangle, zigzag, etc.)
- **Pin positions** -- where connection stubs appear, on an integer grid
- **Pin labels** -- the names displayed next to each pin

Aelm provides **35 built-in symbol templates** covering passive components, semiconductors, active devices, parametric ICs/connectors, and power/ground flags.

> **Symbols vs. Parts** — a symbol is just the drawing. A [part](en-DSL-Part-Definition) is a named component that *uses* a symbol and adds electrical info (pin names, footprint, parameters). [`stdlib` parts](en-Stdlib-Parts) like `Resistor` and `OpAmp` are thin wrappers that pick a built-in symbol (`resistor`, `op_amp`) and declare the pins / footprints for it. Built-in symbols are baked into the Aelm binary and are always available — you never need a `use` statement to reach them.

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

---

## Block Diagram Symbols (Phase 4.5-G, Issue #163)

New built-in symbols introduced for block / flow diagrams. Full descriptions land with Phase 4.5-J (#166). Each is pin-less except `antenna` (1 feed pin).

### Basic Shapes (BD-SYM-011)

- `block_rect` — rectangle
- `block_rounded_rect` — rounded rectangle
- `block_circle` — circle
- `block_hexagon` — hexagon
- `block_cloud` — cloud shape
- `block_parallelogram` — parallelogram

### Stereotypes (BD-SYM-013)

- `actor` — stick figure
- `database` — horizontal cylinder
- `cylinder` — vertical cylinder
- `queue` — rectangle with right semicircle
- `antenna` — triangle + waves (1 `feed` pin, upward)
- `display_monitor` — rounded rectangle with stand
- `sensor` — hexagon with sensor glyph
- `server` — rectangle with horizontal stripes
- `storage_disk` — cylinder with diagonal stripe

### Signal Sources (BD-SYM-014)

- `oscillator_block`
- `signal_generator`
- `clock_source`
- `noise_source`

---

## Flow-Chart Symbols (Phase 4.5-H, Issue #164)

Ten flow-chart primitives driven by `FOO: flow_node(shape: ...)` and connected via `flow { A -> B }` edges. All are pin-less. Full descriptions land with Phase 4.5-J (#166).

### Terminators (BD-SYM-012)

- `flow_start` — start stadium
- `flow_end` — end stadium

### Processes (BD-SYM-012)

- `flow_process` — rectangle
- `flow_decision` — diamond
- `flow_io` — parallelogram
- `flow_subprocess` — rectangle with inner rails
- `flow_connector` — small circle
- `flow_document` — wavy-bottom rectangle
- `flow_delay` — D shape
- `flow_manual` — trapezoid (short top)
