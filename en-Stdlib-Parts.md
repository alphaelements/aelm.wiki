# Standard Library Parts Catalog

> [Japanese version / 日本語版はこちら](ja-Stdlib-Parts)

## Overview

The AELM standard library (`stdlib/`) provides 20 reusable electronic component definitions across 5 category files. These parts cover passive components, semiconductors, ICs, connectors, and power/ground symbols -- everything needed to describe common circuits.

> **Parts vs. built-in symbols** — each stdlib part picks a [built-in symbol](en-Stdlib-Symbols) for its shape and adds the electrical contract on top (pin names, footprints, metadata). For example `stdlib`'s `Resistor` uses the built-in `resistor` symbol and declares `p1`/`p2` as passive pins. You can skip `use std::passive::Resistor` entirely and define your own `part` referencing the same built-in — built-ins are always available without a `use` statement. `stdlib` parts exist so you don't have to re-type those boilerplate declarations.

Import parts using the `use` statement with the `std::` prefix:

```
use std::category::PartName
```

## Import Syntax

Import a single part:

```
use std::passive::Resistor
```

Import multiple parts from the same category:

```
use std::passive::{Resistor, Capacitor, Inductor}
```

Import from multiple categories:

```
use std::passive::{Resistor, Capacitor}
use std::semiconductor::{LED, NPN}
use std::power::{VCC, GND}
```

---

## Passive Components (`passive.alib`)

### Resistor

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
    footprints {
        default: "0603"
        alternatives: ["0402", "0805", "1206", "2512"]
    }
}
```

**Pinout**

| Pin  | Direction | Position |
|------|-----------|----------|
| `p1` | passive   | @1       |
| `p2` | passive   | @2       |

**Footprints**

| Package | Description          |
|---------|----------------------|
| 0603    | Default, 0.6x0.3 mm |
| 0402    | Compact              |
| 0805    | Standard             |
| 1206    | Power                |
| 2512    | High-power           |

**Usage Example**

```
use std::passive::Resistor
use std::power::{VCC, GND}

module voltage_divider {
    instances {
        R1: Resistor(value: 10k)
        R2: Resistor(value: 4.7k)
        PWR: VCC
        GND0: GND
    }
    connections {
        PWR.pin -- R1.p1
        R1.p2 -- R2.p1
        R2.p2 -- GND0.pin
    }
}
```

---

### Capacitor

```
part Capacitor {
    params {
        value: Farad = 100n
    }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: capacitor
    footprints {
        default: "0603"
        alternatives: ["0402", "0805", "1206"]
    }
}
```

**Pinout**

| Pin  | Direction | Position |
|------|-----------|----------|
| `p1` | passive   | @1       |
| `p2` | passive   | @2       |

**Footprints**

| Package | Description          |
|---------|----------------------|
| 0603    | Default, 0.6x0.3 mm |
| 0402    | Compact              |
| 0805    | Standard             |
| 1206    | Power                |

**Usage Example**

```
use std::passive::Capacitor
use std::power::{VCC, GND}

module bypass_cap {
    instances {
        C1: Capacitor(value: 100n)
        PWR: VCC
        GND0: GND
    }
    connections {
        PWR.pin -- C1.p1
        C1.p2 -- GND0.pin
    }
}
```

---

### Inductor

```
part Inductor {
    params {
        value: Henry = 10u
    }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: inductor
    footprints {
        default: "0603"
        alternatives: ["0805", "1008", "1210"]
    }
}
```

**Pinout**

| Pin  | Direction | Position |
|------|-----------|----------|
| `p1` | passive   | @1       |
| `p2` | passive   | @2       |

**Footprints**

| Package | Description             |
|---------|-------------------------|
| 0603    | Default, 0.6x0.3 mm    |
| 0805    | Standard                |
| 1008    | Mid-power               |
| 1210    | High-current            |

**Usage Example**

```
use std::passive::{Inductor, Capacitor}

module lc_filter {
    instances {
        L1: Inductor(value: 10u)
        C1: Capacitor(value: 100n)
    }
    connections {
        L1.p2 -- C1.p1
    }
}
```

---

## Semiconductor Components (`semiconductor.alib`)

### Diode

```
part Diode {
    pins {
        a: passive @1
        k: passive @2
    }
    symbol: diode
    footprints {
        default: "SOD-323"
        alternatives: ["SOD-123", "SMA", "SMB"]
    }
}
```

**Pinout**

| Pin | Direction | Position | Description |
|-----|-----------|----------|-------------|
| `a` | passive   | @1       | Anode       |
| `k` | passive   | @2       | Cathode     |

**Footprints**

| Package | Description       |
|---------|-------------------|
| SOD-323 | Default, compact  |
| SOD-123 | Small outline     |
| SMA     | Standard          |
| SMB     | High-power        |

**Usage Example**

```
use std::semiconductor::Diode

module rectifier {
    instances {
        D1: Diode
    }
    connections {
        D1.a -- input
        D1.k -- output
    }
}
```

---

### LED

```
part LED {
    pins {
        a: passive @1
        k: passive @2
    }
    symbol: led
    footprints {
        default: "0603"
        alternatives: ["0805", "1206"]
    }
}
```

**Pinout**

| Pin | Direction | Position | Description |
|-----|-----------|----------|-------------|
| `a` | passive   | @1       | Anode       |
| `k` | passive   | @2       | Cathode     |

**Usage Example**

```
use std::semiconductor::LED
use std::passive::Resistor
use std::power::{VCC, GND}

module led_circuit {
    instances {
        LED1: LED
        R1: Resistor(value: 330)
        PWR: VCC
        GND0: GND
    }
    connections {
        PWR.pin -- R1.p1
        R1.p2 -- LED1.a
        LED1.k -- GND0.pin
    }
}
```

---

### Zener

```
part Zener {
    params {
        voltage: Volt = 3.3
    }
    pins {
        a: passive @1
        k: passive @2
    }
    symbol: zener
    footprints {
        default: "SOD-323"
        alternatives: ["SOD-123", "SMA"]
    }
}
```

**Pinout**

| Pin | Direction | Position | Description |
|-----|-----------|----------|-------------|
| `a` | passive   | @1       | Anode       |
| `k` | passive   | @2       | Cathode     |

**Usage Example**

```
use std::semiconductor::Zener
use std::passive::Resistor
use std::power::{VCC, GND}

module zener_regulator {
    instances {
        D1: Zener(voltage: 3.3)
        R1: Resistor(value: 1k)
        PWR: VCC
        GND0: GND
    }
    connections {
        PWR.pin -- R1.p1
        R1.p2 -- D1.k
        D1.a -- GND0.pin
    }
}
```

---

### NPN

```
part NPN {
    pins {
        b: input @1
        c: output @2
        e: passive @3
    }
    symbol: transistor_npn
    footprints {
        default: "SOT-23"
        alternatives: ["SOT-223", "TO-92"]
    }
}
```

**Pinout**

| Pin | Direction | Position | Description |
|-----|-----------|----------|-------------|
| `b` | input     | @1       | Base        |
| `c` | output    | @2       | Collector   |
| `e` | passive   | @3       | Emitter     |

**Usage Example**

```
use std::semiconductor::NPN
use std::passive::Resistor
use std::power::{VCC, GND}

module npn_switch {
    instances {
        Q1: NPN
        RB: Resistor(value: 10k)
        RC: Resistor(value: 1k)
        PWR: VCC
        GND0: GND
    }
    connections {
        RB.p2 -- Q1.b
        PWR.pin -- RC.p1
        RC.p2 -- Q1.c
        Q1.e -- GND0.pin
    }
}
```

---

### PNP

```
part PNP {
    pins {
        b: input @1
        c: output @2
        e: passive @3
    }
    symbol: transistor_pnp
    footprints {
        default: "SOT-23"
        alternatives: ["SOT-223", "TO-92"]
    }
}
```

**Pinout**

| Pin | Direction | Position | Description |
|-----|-----------|----------|-------------|
| `b` | input     | @1       | Base        |
| `c` | output    | @2       | Collector   |
| `e` | passive   | @3       | Emitter     |

**Usage Example**

```
use std::semiconductor::PNP
use std::passive::Resistor
use std::power::{VCC, GND}

module pnp_switch {
    instances {
        Q1: PNP
        RB: Resistor(value: 10k)
        RC: Resistor(value: 1k)
        PWR: VCC
        GND0: GND
    }
    connections {
        PWR.pin -- Q1.e
        RB.p2 -- Q1.b
        Q1.c -- RC.p1
        RC.p2 -- GND0.pin
    }
}
```

---

### NMOS

```
part NMOS {
    pins {
        g: input @1
        d: output @2
        s: passive @3
    }
    symbol: transistor_nmos
    footprints {
        default: "SOT-23"
        alternatives: ["SOT-223", "DPAK"]
    }
}
```

**Pinout**

| Pin | Direction | Position | Description |
|-----|-----------|----------|-------------|
| `g` | input     | @1       | Gate        |
| `d` | output    | @2       | Drain       |
| `s` | passive   | @3       | Source      |

**Usage Example**

```
use std::semiconductor::NMOS
use std::passive::Resistor
use std::power::{VCC, GND}

module nmos_switch {
    instances {
        M1: NMOS
        RD: Resistor(value: 1k)
        PWR: VCC
        GND0: GND
    }
    connections {
        PWR.pin -- RD.p1
        RD.p2 -- M1.d
        M1.s -- GND0.pin
    }
}
```

---

### PMOS

```
part PMOS {
    pins {
        g: input @1
        d: output @2
        s: passive @3
    }
    symbol: transistor_pmos
    footprints {
        default: "SOT-23"
        alternatives: ["SOT-223", "DPAK"]
    }
}
```

**Pinout**

| Pin | Direction | Position | Description |
|-----|-----------|----------|-------------|
| `g` | input     | @1       | Gate        |
| `d` | output    | @2       | Drain       |
| `s` | passive   | @3       | Source      |

**Usage Example**

```
use std::semiconductor::PMOS
use std::passive::Resistor
use std::power::{VCC, GND}

module pmos_switch {
    instances {
        M1: PMOS
        RD: Resistor(value: 1k)
        PWR: VCC
        GND0: GND
    }
    connections {
        PWR.pin -- M1.s
        RD.p1 -- M1.d
        RD.p2 -- GND0.pin
    }
}
```

---

## Integrated Circuits (`ic.alib`)

### OpAmp

```
part OpAmp {
    pins {
        inp: input @1
        inm: input @2
        out: output @3
        vcc: power @4
        vee: power @5
    }
    symbol: op_amp
    footprints {
        default: "SOIC-8"
        alternatives: ["DIP-8", "MSOP-8"]
    }
}
```

**Pinout**

| Pin   | Direction | Position | Description          |
|-------|-----------|----------|----------------------|
| `inp` | input     | @1       | Non-inverting input  |
| `inm` | input     | @2       | Inverting input      |
| `out` | output    | @3       | Output               |
| `vcc` | power     | @4       | Positive supply      |
| `vee` | power     | @5       | Negative supply      |

**Footprints**

| Package | Description               |
|---------|---------------------------|
| SOIC-8  | Default, surface mount    |
| DIP-8   | Through-hole              |
| MSOP-8  | Miniature surface mount   |

**Usage Example**

```
use std::ic::OpAmp
use std::passive::{Resistor, Capacitor}
use std::power::{VCC, GND}

module inverting_amp {
    instances {
        U1: OpAmp
        R_IN: Resistor(value: 10k)
        R_FB: Resistor(value: 100k)
        PWR: VCC
        GND0: GND
    }
    connections {
        R_IN.p2 -- U1.inm
        R_FB.p1 -- U1.inm
        R_FB.p2 -- U1.out
        U1.inp -- GND0.pin
        U1.vcc -- PWR.pin
        U1.vee -- GND0.pin
    }
}
```

---

### LM358 — Dual Operational Amplifier

```
part LM358 {
    pins {
        out_a: output @1
        inm_a: input @2
        inp_a: input @3
        gnd: ground @4
        inp_b: input @5
        inm_b: input @6
        out_b: output @7
        vcc: power @8
    }
    symbol: ic(left: 4, right: 4)
    units {
        A {
            pins: {
                inp: inp_a
                inm: inm_a
                out: out_a
            }
            symbol: op_amp_signal
        }
        B {
            pins: {
                inp: inp_b
                inm: inm_b
                out: out_b
            }
            symbol: op_amp_signal
        }
        _PWR {
            pins: {
                vcc: vcc
                vee: gnd
            }
            symbol: op_amp_power
        }
    }
    footprints {
        default: "SOIC-8"
        alternatives: ["DIP-8"]
    }
}
```

**Pinout**

| Pin      | Direction | Pad | Description                |
|----------|-----------|-----|----------------------------|
| `out_a`  | output    | @1  | Channel A output           |
| `inm_a`  | input     | @2  | Channel A inverting input  |
| `inp_a`  | input     | @3  | Channel A non-inverting    |
| `gnd`    | ground    | @4  | Shared ground              |
| `inp_b`  | input     | @5  | Channel B non-inverting    |
| `inm_b`  | input     | @6  | Channel B inverting input  |
| `out_b`  | output    | @7  | Channel B output           |
| `vcc`    | power     | @8  | Shared positive supply     |

**Units** — Signal gates A and B use the 3-pin `op_amp_signal` builtin. A dedicated `_PWR` unit carries the shared supply pins on the 2-pin `op_amp_power` builtin. By default `U1: LM358` renders as the package-level `ic(4, 4)` symbol; write `U1: LM358 expand: true` to render the three-symbol split (`U1A`, `U1B`, `U1_PWR`). Each part pin belongs to exactly one unit (see [DSL Part Definition §8](en-DSL-Part-Definition.md#8-units-block)).

**Usage**

```
use std::ic::LM358

module dual_inverter {
    instances {
        U1: LM358
        R_IN_A: Resistor(value: 10k)
        R_FB_A: Resistor(value: 100k)
    }
    connections {
        R_IN_A.p2 -> U1.inm_a
        U1.out_a -> R_FB_A.p1
        R_FB_A.p2 -> U1.inm_a
    }
}
```

Without `expand: true`, `U1` renders as a single `ic(4, 4)` package symbol. With `expand: true`, `U1` becomes **three** symbols: `U1A` (op-amp gate A), `U1B` (op-amp gate B), and `U1_PWR` (the shared VCC/VEE power block). In the split form `U1.vcc` / `U1.gnd` resolve to `U1_PWR.vcc` / `U1_PWR.vee`.

---

## Connectors (`connector.alib`)

### Connector2

```
part Connector2 {
    pins {
        pin_1: passive @1
        pin_2: passive @2
    }
    symbol: connector(count: 2)
    footprints {
        default: "PinHeader_1x02_P2.54mm"
    }
}
```

**Pinout**

| Pin     | Direction | Position |
|---------|-----------|----------|
| `pin_1` | passive   | @1       |
| `pin_2` | passive   | @2       |

**Usage Example**

```
use std::connector::Connector2
use std::power::{VCC, GND}

module power_input {
    instances {
        J1: Connector2
        PWR: VCC
        GND0: GND
    }
    connections {
        J1.pin_1 -- PWR.pin
        J1.pin_2 -- GND0.pin
    }
}
```

---

### Connector4

```
part Connector4 {
    pins {
        pin_1: passive @1
        pin_2: passive @2
        pin_3: passive @3
        pin_4: passive @4
    }
    symbol: connector(count: 4)
    footprints {
        default: "PinHeader_1x04_P2.54mm"
    }
}
```

**Pinout**

| Pin     | Direction | Position |
|---------|-----------|----------|
| `pin_1` | passive   | @1       |
| `pin_2` | passive   | @2       |
| `pin_3` | passive   | @3       |
| `pin_4` | passive   | @4       |

**Usage Example**

```
use std::connector::Connector4

module sensor_header {
    instances {
        J1: Connector4
    }
    connections {
        J1.pin_1 -- vcc_net
        J1.pin_2 -- data_net
        J1.pin_3 -- clk_net
        J1.pin_4 -- gnd_net
    }
}
```

---

## Power & Ground Symbols (`power.alib`)

Power and ground symbols are single-pin parts used to label nets with supply or ground connections.

| Part     | Import Path           | Pin        | Symbol             | Description              |
|----------|-----------------------|------------|--------------------|--------------------------|
| `VCC`    | `std::power::VCC`    | `pin: power @1`   | `power_flag`       | Power supply T-bar       |
| `VDD`    | `std::power::VDD`    | `pin: power @1`   | `power_flag`       | Power supply T-bar       |
| `POWER`  | `std::power::POWER`  | `pin: power @1`   | `power_arrow`      | Power arrow              |
| `GND`    | `std::power::GND`    | `pin: passive @1` | `gnd_flag`         | Signal ground (three lines) |
| `CGND`   | `std::power::CGND`   | `pin: passive @1` | `gnd_triangle`     | Chassis ground (triangle)   |
| `EGND`   | `std::power::EGND`   | `pin: passive @1` | `gnd_earth`        | Earth ground (hatch lines)  |
| `PGND`   | `std::power::PGND`   | `pin: passive @1` | `gnd_protective`   | Protective earth (circle + earth) |

**Usage Example**

```
use std::passive::Capacitor
use std::power::{VCC, VDD, GND, CGND}

module power_example {
    instances {
        C1: Capacitor(value: 100n)
        C2: Capacitor(value: 10u)
        PWR_A: VCC
        PWR_D: VDD
        GND0: GND
        GND1: CGND
    }
    connections {
        PWR_A.pin -- C1.p1
        C1.p2 -- GND0.pin
        PWR_D.pin -- C2.p1
        C2.p2 -- GND1.pin
    }
}
```

---

## Quick Reference Table

| Part         | Import Path                    | Parameters           | Pins | Symbol            |
|--------------|--------------------------------|----------------------|------|-------------------|
| Resistor     | `std::passive::Resistor`       | `value: Ohm = 10k`  | 2    | `resistor`        |
| Capacitor    | `std::passive::Capacitor`      | `value: Farad = 100n`| 2   | `capacitor`       |
| Inductor     | `std::passive::Inductor`       | `value: Henry = 10u` | 2   | `inductor`        |
| Diode        | `std::semiconductor::Diode`    | --                   | 2    | `diode`           |
| LED          | `std::semiconductor::LED`      | --                   | 2    | `led`             |
| Zener        | `std::semiconductor::Zener`    | `voltage: Volt = 3.3`| 2   | `zener`           |
| NPN          | `std::semiconductor::NPN`      | --                   | 3    | `transistor_npn`  |
| PNP          | `std::semiconductor::PNP`      | --                   | 3    | `transistor_pnp`  |
| NMOS         | `std::semiconductor::NMOS`     | --                   | 3    | `transistor_nmos` |
| PMOS         | `std::semiconductor::PMOS`     | --                   | 3    | `transistor_pmos` |
| OpAmp        | `std::ic::OpAmp`               | --                   | 5    | `op_amp`          |
| LM358        | `std::ic::LM358`               | units A/B            | 8    | `op_amp` (×2)     |
| Connector2   | `std::connector::Connector2`   | --                   | 2    | `connector(2)`    |
| Connector4   | `std::connector::Connector4`   | --                   | 4    | `connector(4)`    |
| VCC          | `std::power::VCC`              | --                   | 1    | `power_flag`      |
| VDD          | `std::power::VDD`              | --                   | 1    | `power_flag`      |
| POWER        | `std::power::POWER`            | --                   | 1    | `power_arrow`     |
| GND          | `std::power::GND`              | --                   | 1    | `gnd_flag`        |
| CGND         | `std::power::CGND`             | --                   | 1    | `gnd_triangle`    |
| EGND         | `std::power::EGND`             | --                   | 1    | `gnd_earth`       |
| PGND         | `std::power::PGND`             | --                   | 1    | `gnd_protective`  |
