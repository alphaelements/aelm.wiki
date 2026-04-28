# Standard Library Parts Catalog

> [Japanese version / 日本語版はこちら](ja-Stdlib-Parts)

## Overview

The AELM standard library (`stdlib/`) provides 42 reusable electronic component definitions across 5 category files. These parts cover passive components, semiconductors, ICs, connectors, and power/ground symbols -- everything needed to describe common circuits.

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

### ResistorV

```
part ResistorV {
    params {
        value: Ohm = 10k
    }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: resistor_vertical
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
use std::passive::ResistorV

module vertical_pullup {
    instances {
        R1: ResistorV(value: 10k)
    }
}
```

---

### CapacitorP

```
part CapacitorP {
    params {
        value: Farad = 47u
    }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: capacitor_polarized
    footprints {
        default: "0603"
        alternatives: ["0402", "0805", "1206"]
    }
}
```

**Pinout**

| Pin  | Direction | Position | Description  |
|------|-----------|----------|--------------|
| `p1` | passive   | @1       | + (anode)    |
| `p2` | passive   | @2       | − (cathode)  |

**Footprints**

| Package | Description          |
|---------|----------------------|
| 0603    | Default, 0.6x0.3 mm |
| 0402    | Compact              |
| 0805    | Standard             |
| 1206    | Power                |

**Usage Example**

```
use std::passive::CapacitorP
use std::power::{VCC, GND}

module bulk_cap {
    instances {
        C1: CapacitorP(value: 100u)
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

### Fuse

```
part Fuse {
    params {
        rating: Ampere = 1
    }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: fuse
    footprints {
        default: "1206FF"
        alternatives: ["0805FF", "2410FF"]
    }
}
```

**Pinout**

| Pin  | Direction | Position |
|------|-----------|----------|
| `p1` | passive   | @1       |
| `p2` | passive   | @2       |

**Footprints**

| Package | Description              |
|---------|--------------------------|
| 1206FF  | Default, fuse-rated 1206 |
| 0805FF  | Compact fuse             |
| 2410FF  | High-current fuse        |

**Usage Example**

```
use std::passive::Fuse

module fused_input {
    instances {
        F1: Fuse(rating: 500m)
    }
}
```

---

### FerriteBead

```
part FerriteBead {
    params {
        impedance: Ohm = 60
    }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: ferrite_bead
    footprints {
        default: "0603"
        alternatives: ["0402", "0805"]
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

**Usage Example**

```
use std::passive::FerriteBead
use std::power::{VCC, GND}

module emi_filter {
    instances {
        FB1: FerriteBead(impedance: 600)
        PWR: VCC
        GND0: GND
    }
    connections {
        PWR.pin -- FB1.p1
        FB1.p2 -- GND0.pin
    }
}
```

---

### Potentiometer

```
part Potentiometer {
    params {
        value: Ohm = 10k
    }
    pins {
        p1: passive @1
        p2: passive @2
        wiper: passive @3
    }
    symbol: potentiometer
    footprints {
        default: "3386P"
        alternatives: ["3296W", "RK09L"]
    }
}
```

**Pinout**

| Pin     | Direction | Position | Description             |
|---------|-----------|----------|-------------------------|
| `p1`    | passive   | @1       | Resistive terminal 1    |
| `p2`    | passive   | @2       | Resistive terminal 2    |
| `wiper` | passive   | @3       | Wiper (variable tap)    |

**Footprints**

| Package | Description          |
|---------|----------------------|
| 3386P   | Default, trimmer pot |
| 3296W   | Precision trimmer    |
| RK09L   | Panel-mount          |

**Usage Example**

```
use std::passive::Potentiometer

module volume_control {
    instances {
        POT1: Potentiometer(value: 10k)
    }
    connections {
        POT1.wiper -- output_net
    }
}
```

---

### Transformer

```
part Transformer {
    params {
        ratio: Float = 1.0
    }
    pins {
        pri1: passive @1
        pri2: passive @2
        sec1: passive @3
        sec2: passive @4
    }
    symbol: transformer
    footprints {
        default: "EE16"
        alternatives: ["EE13", "EE19"]
    }
}
```

**Pinout**

| Pin    | Direction | Position | Description       |
|--------|-----------|----------|-------------------|
| `pri1` | passive   | @1       | Primary winding 1 |
| `pri2` | passive   | @2       | Primary winding 2 |
| `sec1` | passive   | @3       | Secondary winding 1 |
| `sec2` | passive   | @4       | Secondary winding 2 |

**Footprints**

| Package | Description          |
|---------|----------------------|
| EE16    | Default, EE16 core   |
| EE13    | Compact              |
| EE19    | Medium               |

**Usage Example**

```
use std::passive::Transformer

module isolation_tx {
    instances {
        T1: Transformer(ratio: 1.0)
    }
    connections {
        T1.pri1 -- vin_pos
        T1.pri2 -- vin_neg
        T1.sec1 -- vout_pos
        T1.sec2 -- vout_neg
    }
}
```

---

### Battery

```
part Battery {
    params {
        voltage: Volt = 1.5
    }
    pins {
        plus: passive @1
        minus: passive @2
    }
    symbol: battery
    footprints {
        default: "CR2032"
        alternatives: ["AA", "AAA"]
    }
}
```

**Pinout**

| Pin     | Direction | Position | Description  |
|---------|-----------|----------|--------------|
| `plus`  | passive   | @1       | Positive (+) |
| `minus` | passive   | @2       | Negative (−) |

**Footprints**

| Package | Description          |
|---------|----------------------|
| CR2032  | Default, coin cell   |
| AA      | AA cell              |
| AAA     | AAA cell             |

**Usage Example**

```
use std::passive::Battery
use std::power::GND

module battery_supply {
    instances {
        BAT1: Battery(voltage: 3.0)
        GND0: GND
    }
    connections {
        BAT1.minus -- GND0.pin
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

### Schottky

```
part Schottky {
    pins {
        a: passive @1
        k: passive @2
    }
    symbol: schottky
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
use std::semiconductor::Schottky

module rectifier {
    instances {
        D1: Schottky
    }
}
```

---

### TVS

```
part TVS {
    params {
        voltage: Volt = 5.0
    }
    pins {
        a: passive @1
        k: passive @2
    }
    symbol: tvs
    footprints {
        default: "SOD-323"
        alternatives: ["SMA", "SMB"]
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
use std::semiconductor::TVS

module esd_protection {
    instances {
        D1: TVS(voltage: 5.0)
    }
}
```

---

### Crystal

```
part Crystal {
    params {
        frequency: Hertz = 16M
    }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: crystal
    footprints {
        default: "HC-49"
        alternatives: ["SMD-3225", "SMD-5032"]
    }
}
```

**Pinout**

| Pin  | Direction | Position |
|------|-----------|----------|
| `p1` | passive   | @1       |
| `p2` | passive   | @2       |

**Usage Example**

```
use std::semiconductor::Crystal

module oscillator {
    instances {
        X1: Crystal(frequency: 16M)
    }
}
```

---

### NMOS_Enh

```
part NMOS_Enh {
    pins {
        g: input @1
        d: output @2
        s: passive @3
    }
    symbol: transistor_nmos_enh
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
use std::semiconductor::NMOS_Enh
use std::power::{VCC, GND}

module nmos_enh_switch {
    instances {
        M1: NMOS_Enh
        PWR: VCC
        GND0: GND
    }
    connections {
        PWR.pin -- M1.d
        M1.s -- GND0.pin
    }
}
```

---

### NMOS_Dep

```
part NMOS_Dep {
    pins {
        g: input @1
        d: output @2
        s: passive @3
    }
    symbol: transistor_nmos_dep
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

---

### PMOS_Enh

```
part PMOS_Enh {
    pins {
        g: input @1
        d: output @2
        s: passive @3
    }
    symbol: transistor_pmos_enh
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

---

### PMOS_Dep

```
part PMOS_Dep {
    pins {
        g: input @1
        d: output @2
        s: passive @3
    }
    symbol: transistor_pmos_dep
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

### Regulator3Pin

```
part Regulator3Pin {
    params {
        output_voltage: Volt = 5.0
    }
    pins {
        vin: power @1
        gnd: ground @2
        vout: power @3
    }
    symbol: regulator_3pin
    footprints {
        default: "TO-220"
        alternatives: ["TO-252", "SOT-223"]
    }
}
```

**Pinout**

| Pin    | Direction | Position | Description    |
|--------|-----------|----------|----------------|
| `vin`  | power     | @1       | Input voltage  |
| `gnd`  | ground    | @2       | Ground         |
| `vout` | power     | @3       | Output voltage |

**Footprints**

| Package | Description              |
|---------|--------------------------|
| TO-220  | Default, through-hole    |
| TO-252  | DPAK, surface mount      |
| SOT-223 | Compact surface mount    |

**Usage Example**

```
use std::ic::Regulator3Pin
use std::passive::Capacitor
use std::power::GND

module lm7805 {
    instances {
        U1: Regulator3Pin(output_voltage: 5.0)
        CIN: Capacitor(value: 100n)
        COUT: Capacitor(value: 10u)
        GND0: GND
    }
    connections {
        U1.vin -- CIN.p1
        CIN.p2 -- GND0.pin
        U1.vout -- COUT.p1
        COUT.p2 -- GND0.pin
        U1.gnd -- GND0.pin
    }
}
```

---

## Connectors (`connector.alib`)

### Connector1

```
part Connector1 {
    pins {
        pin_1: passive @1
    }
    symbol: connector(count: 1)
    footprints {
        default: "PinHeader_1x01_P2.54mm"
        alternatives: ["TestPoint_Pad_1.0x1.0mm"]
    }
}
```

**Pinout**

| Pin     | Direction | Position |
|---------|-----------|----------|
| `pin_1` | passive   | @1       |

**Usage Example**

```
use std::connector::Connector1

module test_point_demo {
    instances {
        TP1: Connector1 place: (0, 0)
    }
}
```

---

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

### Connector3

```
part Connector3 {
    pins {
        pin_1: passive @1
        pin_2: passive @2
        pin_3: passive @3
    }
    symbol: connector(count: 3)
    footprints { default: "PinHeader_1x03_P2.54mm" }
}
```

| Pin     | Direction | Position |
|---------|-----------|----------|
| `pin_1`…`pin_3` | passive | @1…@3 |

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

### Connector5

```
part Connector5 {
    pins {
        pin_1: passive @1  pin_2: passive @2  pin_3: passive @3
        pin_4: passive @4  pin_5: passive @5
    }
    symbol: connector(count: 5)
    footprints { default: "PinHeader_1x05_P2.54mm" }
}
```

| Pin     | Direction | Position |
|---------|-----------|----------|
| `pin_1`…`pin_5` | passive | @1…@5 |

---

### Connector6

```
part Connector6 {
    pins {
        pin_1: passive @1  pin_2: passive @2  pin_3: passive @3
        pin_4: passive @4  pin_5: passive @5  pin_6: passive @6
    }
    symbol: connector(count: 6)
    footprints { default: "PinHeader_1x06_P2.54mm" }
}
```

| Pin     | Direction | Position |
|---------|-----------|----------|
| `pin_1`…`pin_6` | passive | @1…@6 |

---

### Connector8

```
part Connector8 {
    pins {
        pin_1: passive @1  pin_2: passive @2  pin_3: passive @3
        pin_4: passive @4  pin_5: passive @5  pin_6: passive @6
        pin_7: passive @7  pin_8: passive @8
    }
    symbol: connector(count: 8)
    footprints { default: "PinHeader_1x08_P2.54mm" }
}
```

| Pin     | Direction | Position |
|---------|-----------|----------|
| `pin_1`…`pin_8` | passive | @1…@8 |

---

### Connector10

```
part Connector10 {
    pins {
        pin_1: passive @1  pin_2: passive @2  pin_3: passive @3
        pin_4: passive @4  pin_5: passive @5  pin_6: passive @6
        pin_7: passive @7  pin_8: passive @8  pin_9: passive @9
        pin_10: passive @10
    }
    symbol: connector(count: 10)
    footprints { default: "PinHeader_1x10_P2.54mm" }
}
```

| Pin     | Direction | Position |
|---------|-----------|----------|
| `pin_1`…`pin_10` | passive | @1…@10 |

---

### Connector12

```
part Connector12 {
    pins {
        pin_1: passive @1  pin_2: passive @2  pin_3: passive @3
        pin_4: passive @4  pin_5: passive @5  pin_6: passive @6
        pin_7: passive @7  pin_8: passive @8  pin_9: passive @9
        pin_10: passive @10  pin_11: passive @11  pin_12: passive @12
    }
    symbol: connector(count: 12)
    footprints { default: "PinHeader_1x12_P2.54mm" }
}
```

| Pin     | Direction | Position |
|---------|-----------|----------|
| `pin_1`…`pin_12` | passive | @1…@12 |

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
| Resistor     | `std::passive::Resistor`       | `value: Ohm = 10k`    | 2    | `resistor`            |
| Capacitor    | `std::passive::Capacitor`      | `value: Farad = 100n` | 2    | `capacitor`           |
| Inductor     | `std::passive::Inductor`       | `value: Henry = 10u`  | 2    | `inductor`            |
| ResistorV    | `std::passive::ResistorV`      | `value: Ohm = 10k`    | 2    | `resistor_vertical`   |
| CapacitorP   | `std::passive::CapacitorP`     | `value: Farad = 47u`  | 2    | `capacitor_polarized` |
| Fuse         | `std::passive::Fuse`           | `rating: Ampere = 1`  | 2    | `fuse`                |
| FerriteBead  | `std::passive::FerriteBead`    | `impedance: Ohm = 60` | 2    | `ferrite_bead`        |
| Potentiometer| `std::passive::Potentiometer`  | `value: Ohm = 10k`    | 3    | `potentiometer`       |
| Transformer  | `std::passive::Transformer`    | `ratio: Float = 1.0`  | 4    | `transformer`         |
| Battery      | `std::passive::Battery`        | `voltage: Volt = 1.5` | 2    | `battery`             |
| Diode        | `std::semiconductor::Diode`    | --                   | 2    | `diode`           |
| LED          | `std::semiconductor::LED`      | --                   | 2    | `led`             |
| Zener        | `std::semiconductor::Zener`    | `voltage: Volt = 3.3`| 2   | `zener`           |
| NPN          | `std::semiconductor::NPN`      | --                   | 3    | `transistor_npn`  |
| PNP          | `std::semiconductor::PNP`      | --                   | 3    | `transistor_pnp`  |
| NMOS         | `std::semiconductor::NMOS`     | --                   | 3    | `transistor_nmos` |
| PMOS         | `std::semiconductor::PMOS`     | --                   | 3    | `transistor_pmos` |
| Schottky     | `std::semiconductor::Schottky` | --                   | 2    | `schottky`            |
| TVS          | `std::semiconductor::TVS`      | `voltage: Volt = 5.0` | 2   | `tvs`                 |
| Crystal      | `std::semiconductor::Crystal`  | `frequency: Hertz = 16M` | 2 | `crystal`             |
| NMOS_Enh     | `std::semiconductor::NMOS_Enh` | --                   | 3    | `transistor_nmos_enh` |
| NMOS_Dep     | `std::semiconductor::NMOS_Dep` | --                   | 3    | `transistor_nmos_dep` |
| PMOS_Enh     | `std::semiconductor::PMOS_Enh` | --                   | 3    | `transistor_pmos_enh` |
| PMOS_Dep     | `std::semiconductor::PMOS_Dep` | --                   | 3    | `transistor_pmos_dep` |
| OpAmp        | `std::ic::OpAmp`               | --                   | 5    | `op_amp`          |
| LM358        | `std::ic::LM358`               | units A/B            | 8    | `op_amp` (×2)     |
| Regulator3Pin| `std::ic::Regulator3Pin`       | `output_voltage: Volt = 5.0` | 3 | `regulator_3pin` |
| Connector1   | `std::connector::Connector1`   | --                   | 1    | `connector(1)`    |
| Connector2   | `std::connector::Connector2`   | --                   | 2    | `connector(2)`    |
| Connector3   | `std::connector::Connector3`   | --                   | 3    | `connector(3)`    |
| Connector4   | `std::connector::Connector4`   | --                   | 4    | `connector(4)`    |
| Connector5   | `std::connector::Connector5`   | --                   | 5    | `connector(5)`    |
| Connector6   | `std::connector::Connector6`   | --                   | 6    | `connector(6)`    |
| Connector8   | `std::connector::Connector8`   | --                   | 8    | `connector(8)`    |
| Connector10  | `std::connector::Connector10`  | --                   | 10   | `connector(10)`   |
| Connector12  | `std::connector::Connector12`  | --                   | 12   | `connector(12)`   |
| VCC          | `std::power::VCC`              | --                   | 1    | `power_flag`      |
| VDD          | `std::power::VDD`              | --                   | 1    | `power_flag`      |
| POWER        | `std::power::POWER`            | --                   | 1    | `power_arrow`     |
| GND          | `std::power::GND`              | --                   | 1    | `gnd_flag`        |
| CGND         | `std::power::CGND`             | --                   | 1    | `gnd_triangle`    |
| EGND         | `std::power::EGND`             | --                   | 1    | `gnd_earth`       |
| PGND         | `std::power::PGND`             | --                   | 1    | `gnd_protective`  |

## Phase 4.5 Stdlib Additions

Wrappers around the 32 symbol templates added in Aelm 0.2.0. Source: `stdlib/parts/{measurement,sources,switches,optical,thermal,transducer,antenna}.alib`. See [Stdlib Symbols §13](en-Stdlib-Symbols#13-phase-45-stdlib-additions) for the underlying symbol shapes.


### Measurement Instruments (#158) — `stdlib/parts/measurement.alib`

#### `Voltmeter`

Ideal voltmeter — parallel insertion across a circuit element.

```
part Voltmeter {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: voltmeter
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `p1` | passive | Probe |
| `p2` | passive | Probe |

#### `Ammeter`

Ideal ammeter — series insertion in the current path.

```
part Ammeter {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: ammeter
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `p1` | passive | Series in |
| `p2` | passive | Series out |

#### `Ohmmeter`

Ideal ohmmeter for resistance measurement.

```
part Ohmmeter {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: ohmmeter
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `p1` | passive | Probe |
| `p2` | passive | Probe |

#### `ScopeProbe`

Oscilloscope probe — tip + ground clip.

```
part ScopeProbe {
    pins {
        tip: passive @1
        gnd: passive @2
    }
    symbol: oscilloscope_probe
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `tip` | passive | Signal tip |
| `gnd` | passive | Ground clip |

#### `TestPoint`

Single-pin measurement access point.

```
part TestPoint {
    pins {
        pin: passive @1
    }
    symbol: test_point
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `pin` | passive | Probe access |


### Independent and Dependent Sources (#157) — `stdlib/parts/sources.alib`

#### `VDC`

Ideal independent DC voltage source.

```
part VDC {
    pins {
        p_pos: passive @1
        p_neg: passive @2
    }
    symbol: voltage_source_dc
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `p_pos` | passive | Positive (+) |
| `p_neg` | passive | Negative (−) |

#### `VAC`

Ideal independent AC voltage source.

```
part VAC {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: voltage_source_ac
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `p1` | passive | Terminal 1 |
| `p2` | passive | Terminal 2 |

#### `IDC`

Ideal independent DC current source.

```
part IDC {
    pins {
        p_in: passive @1
        p_out: passive @2
    }
    symbol: current_source_dc
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `p_in` | passive | Current in |
| `p_out` | passive | Current out |

#### `IAC`

Ideal independent AC current source.

```
part IAC {
    pins {
        p_in: passive @1
        p_out: passive @2
    }
    symbol: current_source_ac
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `p_in` | passive | Current in |
| `p_out` | passive | Current out |

#### `VCVS`

Voltage-controlled voltage source (SPICE `E`-element).

```
part VCVS {
    pins {
        ctrl_p: passive @1
        ctrl_n: passive @2
        out_p: passive @3
        out_n: passive @4
    }
    symbol: vcvs
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `ctrl_p` | passive | Control + |
| `ctrl_n` | passive | Control − |
| `out_p` | passive | Output + |
| `out_n` | passive | Output − |

#### `VCCS`

Voltage-controlled current source (SPICE `G`-element).

```
part VCCS {
    pins {
        ctrl_p: passive @1
        ctrl_n: passive @2
        out_p: passive @3
        out_n: passive @4
    }
    symbol: vccs
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `ctrl_p` | passive | Control + |
| `ctrl_n` | passive | Control − |
| `out_p` | passive | Output + |
| `out_n` | passive | Output − |

#### `CCVS`

Current-controlled voltage source (SPICE `H`-element).

```
part CCVS {
    pins {
        ctrl_p: passive @1
        ctrl_n: passive @2
        out_p: passive @3
        out_n: passive @4
    }
    symbol: ccvs
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `ctrl_p` | passive | Control + |
| `ctrl_n` | passive | Control − |
| `out_p` | passive | Output + |
| `out_n` | passive | Output − |

#### `CCCS`

Current-controlled current source (SPICE `F`-element).

```
part CCCS {
    pins {
        ctrl_p: passive @1
        ctrl_n: passive @2
        out_p: passive @3
        out_n: passive @4
    }
    symbol: cccs
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `ctrl_p` | passive | Control + |
| `ctrl_n` | passive | Control − |
| `out_p` | passive | Output + |
| `out_n` | passive | Output − |


### Switches and Relays (#159) — `stdlib/parts/switches.alib`

#### `SwitchSPST`

Single-pole single-throw switch.

```
part SwitchSPST {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: switch_spst
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `p1` | passive | Pole |
| `p2` | passive | Throw |

#### `SwitchSPDT`

Single-pole double-throw switch.

```
part SwitchSPDT {
    pins {
        common: passive @1
        no: passive @2
        nc: passive @3
    }
    symbol: switch_spdt
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `common` | passive | Common pole |
| `no` | passive | Normally Open |
| `nc` | passive | Normally Closed |

#### `SwitchDPDT`

Double-pole double-throw switch (two ganged decks).

```
part SwitchDPDT {
    pins {
        a_common: passive @1
        a_no: passive @2
        a_nc: passive @3
        b_common: passive @4
        b_no: passive @5
        b_nc: passive @6
    }
    symbol: switch_dpdt
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `a_common` | passive | Deck A common |
| `a_no` | passive | Deck A NO |
| `a_nc` | passive | Deck A NC |
| `b_common` | passive | Deck B common |
| `b_no` | passive | Deck B NO |
| `b_nc` | passive | Deck B NC |

#### `RelayCoil`

Relay coil (solenoid winding).

```
part RelayCoil {
    pins {
        a: passive @1
        b: passive @2
    }
    symbol: relay_coil
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `a` | passive | Coil terminal |
| `b` | passive | Coil terminal |

#### `RelayContact`

Relay contact deck (SPDT-style with coil-coupling marker).

```
part RelayContact {
    pins {
        common: passive @1
        no: passive @2
        nc: passive @3
    }
    symbol: relay_contact
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `common` | passive | Common pole |
| `no` | passive | Normally Open |
| `nc` | passive | Normally Closed |


### Optical (#159) — `stdlib/parts/optical.alib`

#### `Photodiode`

Photodiode — light-sensitive diode.

```
part Photodiode {
    pins {
        a: passive @1
        k: passive @2
    }
    symbol: photodiode
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `a` | passive | Anode |
| `k` | passive | Cathode |

#### `Phototransistor`

Phototransistor — 2-terminal NPN, no external base lead.

```
part Phototransistor {
    pins {
        c: output @1
        e: passive @2
    }
    symbol: phototransistor
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `c` | output | Collector |
| `e` | passive | Emitter |

#### `Optocoupler`

Optocoupler — LED + phototransistor in an isolated 4-terminal package.

```
part Optocoupler {
    pins {
        a: passive @1
        k: passive @2
        c: passive @3
        e: passive @4
    }
    symbol: optocoupler
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `a` | passive | LED anode |
| `k` | passive | LED cathode |
| `c` | passive | BJT collector |
| `e` | passive | BJT emitter |


### Thermal (#159) — `stdlib/parts/thermal.alib`

#### `ThermistorNTC`

NTC thermistor (negative temperature coefficient).

```
part ThermistorNTC {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: thermistor_ntc
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `p1` | passive | Terminal |
| `p2` | passive | Terminal |

#### `ThermistorPTC`

PTC thermistor (positive temperature coefficient).

```
part ThermistorPTC {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: thermistor_ptc
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `p1` | passive | Terminal |
| `p2` | passive | Terminal |

#### `Thermocouple`

Thermocouple — junction of two dissimilar conductors.

```
part Thermocouple {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: thermocouple
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `p1` | passive | Wire A |
| `p2` | passive | Wire B |


### Electromechanical and Acoustic Transducers (#159) — `stdlib/parts/transducer.alib`

#### `MotorDC`

DC motor.

```
part MotorDC {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: motor_dc
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `p1` | passive | Terminal |
| `p2` | passive | Terminal |

#### `MotorAC`

AC motor.

```
part MotorAC {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: motor_ac
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `p1` | passive | Terminal |
| `p2` | passive | Terminal |

#### `Speaker`

Loudspeaker / driver.

```
part Speaker {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: speaker
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `p1` | passive | Voice-coil |
| `p2` | passive | Voice-coil |

#### `Buzzer`

Audible piezo / electromagnetic buzzer.

```
part Buzzer {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: buzzer
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `p1` | passive | Drive terminal |
| `p2` | passive | Drive terminal |

#### `Microphone`

Microphone (capsule element).

```
part Microphone {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: microphone
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `p1` | passive | Element terminal |
| `p2` | passive | Element terminal |


### Antennas (#159) — `stdlib/parts/antenna.alib`

#### `AntennaMonopole`

Monopole antenna — single feed terminal.

```
part AntennaMonopole {
    pins {
        feed: passive @1
    }
    symbol: antenna_monopole
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `feed` | passive | Single feed |

#### `AntennaDipole`

Dipole antenna — balanced two-terminal feed.

```
part AntennaDipole {
    pins {
        feed_p: passive @1
        feed_n: passive @2
    }
    symbol: antenna_dipole
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `feed_p` | passive | Feed + |
| `feed_n` | passive | Feed − |

#### `AntennaLoop`

Closed-loop antenna with two feed terminals.

```
part AntennaLoop {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: antenna_loop
}
```

| Pin | Direction | Description |
|-----|-----------|-------------|
| `p1` | passive | Feed terminal |
| `p2` | passive | Feed terminal |

