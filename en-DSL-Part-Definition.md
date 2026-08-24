> 📖 [日本語版はこちら](ja-DSL-Part-Definition)

# DSL Part Definition

## 1. Overview

A **part** defines a reusable component template -- the blueprint for electronic components such as resistors, transistors, and integrated circuits. Parts are analogous to classes in object-oriented programming: you define a part once and then create **instances** of it inside a `module` block.

```
// Template definition
part Resistor { ... }

// Instance creation (inside a module)
module MyCircuit {
    instances {
        R1: Resistor(value: 10k)
        R2: Resistor(value: 4.7k)
    }
}
```

Each instance gets a unique reference designator (R1, R2, ...) while sharing the same pin layout, symbol, and footprint defined by its part template.

## 1a. File-level `library {}` Header (Issue #134)

A `.alib` (or `.aelm`) file that is distributed as a library may declare metadata about itself at the very top of the file, before any `use` / `part` / `module` declaration:

```
library {
    name: "@aelm/analog-basic"
    version: "0.1.0"
    license: "MIT"
    authors: ["Alice", "Bob"]
    aelm_version: ">=0.4.2"
}

part OpAmpGeneric { ... }
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Library identifier (e.g., `"@aelm/analog-basic"`). Informational in Phase 1 |
| `version` | string | No | Library semantic version |
| `license` | string | No | SPDX-style license identifier |
| `authors` | array of strings | No | Free-form author list. Empty array is allowed |
| `aelm_version` | string | No | Semver requirement on the AELM toolchain. Parsed and stored; enforcement ships in a later phase |

The header is optional — files without it are backward-compatible. See also [DSL Project Configuration §Libraries](en-DSL-Project-Config#libraries-issue-134) for how libraries are registered.

## 2. Basic Syntax

The minimal valid part requires at least one pin and a symbol reference:

```
part Resistor {
    params {
        value: Ohm = 10k
    }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: resistor
}
```

A part block supports six sub-blocks:

| Sub-block    | Required | Purpose                              |
|--------------|----------|--------------------------------------|
| `params`     | No       | Parameterize component values        |
| `pins`       | Yes      | Define electrical connection points  |
| `symbol`     | Yes      | Select the schematic symbol template |
| `footprints` | No       | Specify PCB footprint packages       |
| `metadata`   | No       | Attach descriptive information       |
| `units`      | No       | Define sub-units for multi-unit ICs  |

## 3. Parameters Block

The `params` block declares named parameters with types, units, and optional default values. Parameters let users customize a part at instantiation time.

### Syntax

```
param_name: Type = default_value
```

### Parameter Types

#### SI Unit Types

| Type     | Unit    | Example values         |
|----------|---------|------------------------|
| `Ohm`    | Ohm     | `10k`, `4.7M`, `100`  |
| `Farad`  | Farad   | `100n`, `10u`, `1p`   |
| `Henry`  | Henry   | `10u`, `100n`          |
| `Hertz`  | Hertz   | `16M`, `32.768k`       |
| `Volt`   | Volt    | `3.3`, `5`, `12`       |
| `Ampere` | Ampere  | `500m`, `2`            |
| `Watt`   | Watt    | `0.125`, `1`           |

SI prefix notation is supported: `p` (pico), `n` (nano), `u` (micro), `m` (milli), `k` (kilo), `M` (mega), `G` (giga).

#### Dimensionless Types

| Type      | Description                | Example values          |
|-----------|----------------------------|-------------------------|
| `Float`   | Floating-point number      | `3.14`, `0.5`           |
| `Percent` | Percentage value           | `1`, `5`, `10`          |
| `Length`  | Physical length            | `2.54`                  |
| `Integer` | Integer value              | `8`, `16`, `32`         |
| `String`  | Text string                | `"NPN"`, `"SOT-23"`     |

### Example

```
part Resistor {
    params {
        value: Ohm = 10k
        tolerance: Percent = 1
        power_rating: Watt = 0.125
    }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: resistor
}
```

When instantiated, parameters without defaults must be specified. Parameters with defaults can be overridden:

```
R1: Resistor(value: 4.7k, tolerance: 5)
```

## 4. Pins Block

The `pins` block defines every electrical connection point on the component. Each pin declaration specifies the pin name, electrical type, pad number, and optional side hint.

### Syntax

```
pin_name: electrical_type @pad_number [side: left|right|top|bottom]
```

- **`pin_name`** -- Identifier for the pin. Use `snake_case` or `UPPER` naming.
- **`electrical_type`** -- One of eight types that control DRC behavior (see below).
- **`@pad_number`** -- Maps the logical pin to a physical pad on the footprint.
- **`side`** -- Optional hint for symbol rendering placement.

### Electrical Types

AELM defines eight electrical types. Each type carries semantic meaning used by the Design Rule Check (DRC) engine.

#### `input` -- Signal Input

An input pin must be driven by exactly one output or bidirectional source. DRC flags unconnected inputs as errors, since a floating input is almost always a design mistake.

```
non_inv: input @3 [side: left]
```

#### `output` -- Signal Output

An output pin drives a signal onto a net. DRC prevents multiple outputs from connecting to the same net (bus contention). One output can drive multiple inputs.

```
out: output @1 [side: right]
```

#### `passive` -- Passive Element

Passive pins have no inherent direction. They are used for resistor leads, capacitor plates, inductor terminals, and similar two-terminal devices. DRC allows any number of passive pins on a net.

```
p1: passive @1
p2: passive @2
```

#### `power` -- Power Supply

Power pins connect to supply rails (VCC, 3V3, 5V, etc.). DRC ensures power pins are connected to appropriate power nets and flags direct connections between different power domains.

```
vcc: power @8 [side: top]
```

#### `ground` -- Ground Reference

Ground pins connect to ground planes (GND, AGND, DGND). DRC treats ground pins similarly to power pins but recognizes them as the reference potential.

```
gnd: ground @4 [side: bottom]
```

#### `bidirectional` -- Bidirectional Signal

Bidirectional pins can both drive and receive signals. Common on I2C data lines (SDA), data buses, and GPIO pins. DRC allows multiple bidirectional pins on the same net.

```
sda: bidirectional @5 [side: left]
```

#### `open_collector` -- Open Collector/Drain

Open collector (or open drain) outputs require an external pull-up resistor to function. DRC warns if an open collector pin is not connected to a net that also has a pull-up path to a power rail.

```
int_n: open_collector @3 [side: right]
```

#### `no_connect` -- Not Connected

Marks a pin as intentionally unused. DRC skips connectivity checks for this pin, preventing false "unconnected pin" warnings.

```
nc: no_connect @6
```

### Side Hints

The optional `[side: ...]` hint controls where the pin appears on the schematic symbol:

| Side     | Typical usage                         |
|----------|---------------------------------------|
| `left`   | Inputs, control signals               |
| `right`  | Outputs                               |
| `top`    | Power supply (VCC, VDD)               |
| `bottom` | Ground, substrate                     |

When omitted, the symbol template determines pin placement automatically.

## 5. Symbol Reference

The `symbol` field selects the graphical template used to render the part on the schematic. AELM provides 35 built-in symbol templates.

### Syntax

```
symbol: template_name
```

For parametric templates, pass arguments:

```
symbol: ic(left: 4, right: 4)
```

### Common Symbol Templates

| Template              | Description                         | Typical use         |
|-----------------------|-------------------------------------|---------------------|
| `resistor`            | Resistor symbol (zigzag pattern)    | Resistor, fuse      |
| `capacitor`           | Non-polarized capacitor             | Ceramic, film caps  |
| `capacitor_polarized` | Polarized capacitor with +/- marks  | Electrolytic, tantalum |
| `inductor`            | Inductor coil symbol                | Inductors, chokes   |
| `diode`               | Standard diode                      | Signal/rectifier    |
| `led`                 | LED with light arrows               | LEDs                |
| `zener`               | Zener diode                         | Voltage regulators  |
| `transistor_npn`      | NPN bipolar transistor              | BJT NPN             |
| `transistor_pnp`      | PNP bipolar transistor              | BJT PNP             |
| `transistor_nmos`     | N-channel MOSFET                    | NMOS FET            |
| `transistor_pmos`     | P-channel MOSFET                    | PMOS FET            |
| `op_amp`              | Operational amplifier triangle      | Op-amps, comparators|
| `ic(left:N, right:M)` | Generic IC with N left, M right pins | ICs, microcontrollers |
| `connector(count:N)`  | Connector with N pins               | Headers, connectors |
| `power_flag`          | Power supply marker                 | VCC, 3V3            |
| `gnd_flag`            | Ground marker                       | GND, AGND           |

For the complete catalog of all 35 symbol templates, see [Symbol Templates](Stdlib-Symbols).

## 6. Footprints Block

The `footprints` block specifies which physical PCB packages are compatible with this part. A default footprint is always specified, with optional alternatives listed.

### Syntax

```
footprints {
    default: "0603"
    alternatives: ["0402", "0805", "1206"]
}
```

- **`default`** -- The primary footprint package. Used when no override is given.
- **`alternatives`** -- A list of other compatible packages the user can select at design time.

### Package Naming

Footprint names follow industry-standard conventions:

- **Metric/Imperial chip sizes**: `"0402"`, `"0603"`, `"0805"`, `"1206"`
- **Semiconductor packages**: `"SOT-23"`, `"SOT-223"`, `"SOIC-8"`, `"TQFP-32"`
- **Through-hole**: `"DIP-8"`, `"TO-92"`, `"TO-220"`
- **Connectors**: `"PinHeader_1x04"`, `"JST-XH-2"`

## 7. Metadata Block

The `metadata` block attaches descriptive key-value pairs to a part. This information is used for BOM generation, search, and documentation. All values are strings or string arrays.

### Syntax

```
metadata {
    description: "Chip resistor, thick film"
    categories: ["passive", "resistor"]
    manufacturer: "Yageo"
    part_number: "RC0603FR-0710KL"
    datasheet: "https://www.yageo.com/datasheet/RC0603.pdf"
}
```

Common metadata keys:

| Key             | Type          | Description                      |
|-----------------|---------------|----------------------------------|
| `description`   | String        | Human-readable description       |
| `categories`    | String array  | Classification tags              |
| `manufacturer`  | String        | Component manufacturer           |
| `part_number`   | String        | Manufacturer part number         |
| `datasheet`     | String        | URL to datasheet                 |

The metadata block is free-form -- you can add any key-value pairs relevant to your project. Any key beyond the common ones above is automatically usable as a **custom field** for display on the schematic -- see [Field Display](en-DSL-Fields).

## 8. Units Block

The `units` block defines sub-units within a single physical package. This is used for multi-unit parts such as dual op-amps, quad logic gates, or multi-channel devices.

### Concept

A dual op-amp (e.g., LM358) contains two independent op-amp circuits in one IC package. Each sub-unit (A and B) has its own set of signal pins, while power pins are shared across the package.

When instantiated, each unit appears with a suffix: `U1A`, `U1B`, etc.

### Syntax

```
part DualOpAmp {
    params {
        gain_bandwidth: Hertz = 1M
    }
    pins {
        // Unit A signal pins
        non_inv_a: input @3
        inv_a: input @2
        out_a: output @1
        // Unit B signal pins
        non_inv_b: input @5
        inv_b: input @6
        out_b: output @7
        // Shared power pins
        vcc: power @8 [side: top]
        gnd: ground @4 [side: bottom]
    }
    footprints {
        default: "SOIC-8"
        alternatives: ["DIP-8", "TSSOP-8"]
    }
    units {
        A {
            pins: [non_inv_a, inv_a, out_a]
            symbol: op_amp
        }
        B {
            pins: [non_inv_b, inv_b, out_b]
            symbol: op_amp
        }
    }
    metadata {
        description: "Dual operational amplifier"
        categories: ["analog", "op-amp"]
    }
}
```

### Explicit Pin Mapping (recommended)

Use the `pins: { symbol_pin: part_pin, ... }` form to explicitly bind each of the unit's symbol pins to a part pin. The binding order must mirror the order the unit's symbol template declares its pins.

```
units {
    A {
        pins: {
            inp: inp_a     // op_amp's INP  <- part pin inp_a
            inm: inm_a     // op_amp's INM  <- inm_a
            out: out_a     // op_amp's OUT  <- out_a
            vcc: vcc       // op_amp's VCC  <- vcc (shared)
            vee: gnd       // op_amp's VEE  <- gnd (shared)
        }
        symbol: op_amp
    }
}
```

This form is deterministic: each part pin is placed at the geometric position the symbol template defines for the named symbol pin. Use this form for real multi-unit parts.

### Legacy Array Form (deprecated)

The earlier `pins: [part_pin_1, part_pin_2, ...]` array form is still accepted but emits a `W-UNITS-LEGACY` warning. It relies on implicit "list position = symbol pin index" ordering, which is fragile for parts whose pad numbering does not line up with the symbol template's pin order. Prefer the mapping form above.

### How Units Render

- Each unit is placed independently on the schematic as a separate symbol (`U1A`, `U1B`, …).
- Every pin declared by the unit (via the mapping form, or the legacy list) is drawn on that unit's symbol. There is no special case for power or ground — the user controls assignment.
- Every part pin must belong to **exactly one** unit. Assigning the same part pin to two units is an error (`E-UNITS-DUPLICATE-PIN-ASSIGNMENT`). Shared rails (VCC/GND) are modeled as a dedicated power-block unit (see the `op_amp_power` builtin, #138).
- A pin listed under no unit is not drawn on any unit symbol. A connection targeting that pin stays on the original `U1` instance name and produces a warning; fix the part definition to assign the pin to at least one unit.
- Each unit may use a different `symbol:` template (e.g. for hybrid packages mixing gate shapes).
- `rotation`, `mirror`, `lock`, `style { ... }` inline properties, and DRC suppressions on the parent instance propagate to every unit.
- Placement hints (`place: pin_relative(U1.out_a)`) resolve to the unit that owns the referenced pin. Targeting a shared-pin anchor is ambiguous and rejected at layout time.

### Instance Naming

An instance declared as `U1: LM358` becomes `U1A`, `U1B`, `U1_PWR` in layout and SVG output (one symbol per unit). The original reference designator (`U1`) and the suffix (`A`, `B`, `_PWR`) are preserved in the layout result's `unit_mapping` field so downstream tools (netlist export, PCB back-annotation) can collapse the units back to a single package.

### Disabling Expansion (`expand: false`)

**Default behaviour**: multi-unit parts (those with a `units {}` block) render as **a single package-level symbol** unless the instance opts into the split form. This matches the "IC is one symbol" convention; you opt into per-unit split drawings only when you need them.

To render the split form, write `expand: true` explicitly.

```aelm
U1: LM358                   // Default: one package symbol
U2: LM358 expand: true      // Split into 3 units (U2A, U2B, U2_PWR)
U3: LM358 expand: false     // Explicit package form (same as default)
```

### Per-Unit Placement Overrides (#137)

Attach a trailing `{ Suffix: hints ... }` block to a multi-unit instance to place each unit independently. The entry's hints (`place:`, `rot:`, `mirror:`, `lock:`) replace the parent instance's hints for the targeted unit only. Units not listed inherit the parent values.

```
module M {
    instances {
        U1: LM358 {
            A:    place: (0, 0)
            B:    place: (0, 10) rot: 180
            _PWR: place: (10, 5)
        }
    }
}
```

Without the block, all expanded units share the parent's `place:` / `rot:` / `mirror:` / `lock:` (or none, in which case force-directed layout arranges them). The block is ignored when `expand: false`.

## 9. Complete Examples

### Simple Passive -- Resistor

```
part Resistor {
    params {
        value: Ohm = 10k
        tolerance: Percent = 1
        power_rating: Watt = 0.125
    }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: resistor
    footprints {
        default: "0603"
        alternatives: ["0402", "0805", "1206"]
    }
    metadata {
        description: "Chip resistor, thick film"
        categories: ["passive", "resistor"]
        manufacturer: "Yageo"
        part_number: "RC0603FR-0710KL"
    }
}
```

### Semiconductor -- NPN Transistor

```
part NPN_2N2222 {
    params {
        hfe_min: Float = 100
        vce_max: Volt = 40
        ic_max: Ampere = 600m
    }
    pins {
        base: input @1 [side: left]
        collector: output @2 [side: top]
        emitter: output @3 [side: bottom]
    }
    symbol: transistor_npn
    footprints {
        default: "SOT-23"
        alternatives: ["TO-92"]
    }
    metadata {
        description: "NPN general-purpose transistor"
        categories: ["semiconductor", "transistor", "bjt"]
        manufacturer: "ON Semiconductor"
        part_number: "MMBT2222A"
    }
}
```

### IC with Parametric Symbol -- SPI Flash

```
part SPIFlash {
    params {
        capacity: Integer = 8
    }
    pins {
        cs_n: input @1 [side: left]
        miso: output @2 [side: right]
        wp_n: input @3 [side: left]
        gnd: ground @4 [side: bottom]
        mosi: input @5 [side: left]
        sck: input @6 [side: left]
        hold_n: input @7 [side: left]
        vcc: power @8 [side: top]
    }
    symbol: ic(left: 5, right: 1)
    footprints {
        default: "SOIC-8"
        alternatives: ["DFN-8", "WSON-8"]
    }
    metadata {
        description: "SPI NOR flash memory"
        categories: ["memory", "flash", "spi"]
        manufacturer: "Winbond"
        part_number: "W25Q64JV"
    }
}
```

### Multi-Unit Part -- Dual Op-Amp

```
part LM358 {
    params {
        gain_bandwidth: Hertz = 1M
        slew_rate: Float = 0.3
    }
    pins {
        // Unit A
        out_a: output @1
        inv_a: input @2
        non_inv_a: input @3
        // Unit B
        out_b: output @7
        inv_b: input @6
        non_inv_b: input @5
        // Shared power
        vcc: power @8 [side: top]
        gnd: ground @4 [side: bottom]
    }
    symbol: op_amp
    footprints {
        default: "SOIC-8"
        alternatives: ["DIP-8", "TSSOP-8"]
    }
    units {
        A {
            pins: [non_inv_a, inv_a, out_a]
            symbol: op_amp
        }
        B {
            pins: [non_inv_b, inv_b, out_b]
            symbol: op_amp
        }
    }
    metadata {
        description: "Dual operational amplifier"
        categories: ["analog", "op-amp"]
        manufacturer: "Texas Instruments"
        part_number: "LM358DR"
    }
}
```

---

## See Also

- [Getting Started](Getting-Started) -- Build your first circuit
- [DSL Overview](DSL-Overview) -- Full language reference
- [DSL Module Definition](DSL-Module-Definition) -- Instantiate parts into circuits
- [DSL Connections](DSL-Connections) -- Wire instances together
- [DSL Field Display](en-DSL-Fields) -- Control which fields are drawn on the schematic and how
- [Symbol Templates](Stdlib-Symbols) -- Full catalog of 35 built-in symbols
- [Parts Catalog](Stdlib-Parts) -- Standard library parts
- [DRC Rules](DRC-Rules) -- Design rule checks and pin type validation
