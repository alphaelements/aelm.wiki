# DSL Connections

> :book: [日本語版はこちら](ja-DSL-Connections)

The `connections` block inside a module defines how component pins are wired together. Each connection statement maps directly to a physical wire (or net) on the schematic. This page covers all connection syntaxes and their usage patterns.

## Overview

Connections describe the electrical wiring between component instances, module ports, and named nets. They live inside the `connections { }` block of a module definition:

```
module Example {
    instances {
        R1: Resistor(value: 10k)
        LED1: LED(color: red)
    }
    connections {
        R1.p2 -> LED1.a
    }
}
```

Each connection statement uses the `->` operator to indicate signal flow from left to right. The renderer uses these declarations to draw wires on the schematic and to perform design rule checks (DRC).

## Chain Connections (`->`)

The chain connection is the most fundamental syntax. It connects two pins with a wire.

### Basic Point-to-Point

```
connections {
    R1.p1 -> Q1.b
    Q1.c -> R2.p1
    R2.p2 -> GND1.pin
}
```

Each line creates a single wire segment between two pin references.

### Multi-Hop Chains

You can chain multiple pins in a single statement. The `->` operator connects each adjacent pair:

```
connections {
    PWR.pin -> R1.p1 -> Q1.c
}
```

This is equivalent to writing two separate statements:

```
connections {
    PWR.pin -> R1.p1
    R1.p1 -> Q1.c
}
```

Multi-hop chains are useful for linear signal paths where components are connected in series:

```
connections {
    // Signal chain: input through filter stages
    INPUT.pin -> C1.p1 -> R1.p1 -> C2.p1 -> R2.p1 -> OUTPUT.pin
}
```

## Port References

Module ports (declared in the `ports` block) are referenced as bare names -- without an instance prefix. Ports serve as the external interface of a module.

```
module Amplifier {
    ports {
        inp: input
        out: output
        vcc: power
        gnd: ground
    }
    instances {
        R_BIAS: Resistor(value: 100k)
        Q1: NPN()
    }
    connections {
        inp -> R_BIAS.p1          // module port to instance pin
        R_BIAS.p2 -> Q1.b        // instance to instance
        Q1.c -> out               // instance pin to module port
        vcc -> Q1.c               // power port
        Q1.e -> gnd               // ground port
    }
}
```

Port references use the port's declared name directly. The port's direction (`input`, `output`, `power`, `ground`) determines signal flow semantics and is validated by DRC.

## Net References

Named nets act as shared connection points. Any pin connected to a net is electrically joined to all other pins on that net. Nets are declared in the `nets` block and referenced as bare names in connections:

```
module PowerDistribution {
    nets {
        vbus: power
        data_line: signal
    }
    instances {
        VCC1: VCC
        U1: MCU()
        U2: Sensor()
    }
    connections {
        VCC1.pin -> vbus          // power source feeds the net
        U1.vcc -> vbus            // MCU draws from the net
        U2.vcc -> vbus            // Sensor draws from the net

        U1.sda -> data_line       // MCU data output
        U2.sda -> data_line       // Sensor data input
    }
}
```

Nets are especially useful when many components share a common signal (power rails, buses, clock lines) and writing individual point-to-point connections would be verbose.

## Net Taps — Shared Power / GND Symbols

Schematic convention draws every ground stub as the same `GND` symbol; pre-v0.3.1 AELM forced authors to invent `GND1` / `GND2` / `GND3` instance names so the diagram rendered three separate labels for what is electrically a single net. From v0.3.1 the `<id>: net <NetName>` instance form lets one net declaration carry as many visual flag taps as the schematic needs, all sharing the net name as the on-screen label.

### Declare the net once, with a symbol

```
nets {
    GND: ground { symbol: gnd_flag }
    VCC: power  { symbol: power_flag }
}
```

The `symbol:` body chooses which template renders the tap. When omitted, `ground` defaults to `gnd_flag` and `power` defaults to `power_flag`.

### Label-only nets (v0.4.2+)

Signal nets like `SDA`, `SCL`, or `CLK` typically appear as a plain text label on a wire stub rather than a flag glyph. Declare the net with `label_only: true` and every tap renders as text only:

```
nets {
    SDA: signal { label_only: true }
}
instances {
    R1: Resistor                    place: (0, 0)
    S1: net SDA                     place: R1.p2(0, 3) rot: 270
}
```

Label-only taps still flow through the same `place:` / `rot:` pipeline. The text follows the wire direction (0° / -90° / +90°) and is never drawn upside down.

### Per-tap symbol override (v0.4.2+)

A single tap can override the net's default symbol via its own `{ symbol: ... }` body. Useful when one ground net needs a mix of analog ground (`gnd_triangle`) and chassis ground (`gnd_earth`) symbols:

```
nets {
    GND: ground { symbol: gnd_flag }
}
instances {
    R1: Resistor                                    place: (0, 0)
    G1: net GND                                     place: R1.p2(0, 3)   // inherits gnd_flag
    G2: net GND { symbol: gnd_triangle }            place: R1.p1(0, 3)   // signal ground variant
}
```

### Label position offset (v0.4.2+)

`label_offset: (dx, dy)` shifts the rendered label from its default anchor by the given number of grid units. Use it when the label collides with a wire or another instance:

```
S1: net SDA { label_offset: (1, 0) }    place: R1.p2(0, 3) rot: 270
```

In the VSCode editor the label has its own draggable handle — drag the text and the editor writes `label_offset: (dx, dy)` back into the source automatically. The drag snaps to half-pitch (0.5 grid) and R rotates the underlying tap (and label) by 90°.

### Place taps as instances

```
instances {
    R1: Resistor(value: 10k)        place: (0, 0)
    G1: net GND                     place: R1.p1(-2, 0)
    G2: net GND                     place: R1.p2(2, 0)
    V1: net VCC                     place: R1.p1(-2, 4)
}
connections {
    R1.p1 -> G1.pin
    R1.p2 -> G2.pin
    V1.pin -> R1.p1
}
```

Taps live in the same `instances { }` block as regular parts, so `place:` / `rot:` / `mirror:` / `lock:` / `style { }` / `#G1` astyle selectors all work identically. Each tap exposes a single pin named `pin`. The on-screen label uses the *net name* (`GND`, `VCC`), not the tap's local instance ID.

### Authoring tips

- Connect to taps explicitly with `<id>.pin` (e.g. `Rin.p1 -> G2.pin`); the router treats it as a normal point-to-point wire.
- The bare-net-name shortcut `Rin.p1 -> GND` is rewritten in v0.4.2+ to the *nearest* tap by Manhattan distance, so it produces a single physical wire to the closest flag instead of a star spanning every tap on the net.
- Tap names should still be unique within the module (`G1`, `G2`, `G3`...) so the editor can stably select / drag / re-style each one.
- Legacy `GND1: GND`, `VCC1: PWR` style stdlib flag instances are auto-migrated to net-taps in v0.4.2+. Multiple instances with the same prefix (`GND1` / `GND2` / `GND3`) share a single inferred net name (`GND`) so the canvas shows one unified label.

### DRC

Two warnings flag common authoring mistakes:

| Code | Severity | Trigger |
|------|----------|---------|
| `W_NET_TAP_ORPHAN` | Warning | A `<id>: net X` tap that no connection statement references — neither `<id>.pin` nor the bare net name `X` |
| `W_NET_UNUSED` | Warning | A `nets { X: ... }` declaration with no taps and no connection references |
| `E_NET_TAP_UNKNOWN_NET` | Error | A `<id>: net X` tap whose `X` is not declared in the module's `nets {}` block |

## Bulk Connections (`[]`)

Bulk connections wire the same pin across multiple instances to a single target. This is ideal for power distribution where many ICs share the same supply pin.

### Syntax

```
connections {
    [U1, U2, U3].vcc -> VCC1.pin
}
```

This single statement connects `U1.vcc`, `U2.vcc`, and `U3.vcc` all to `VCC1.pin`. It is equivalent to:

```
connections {
    U1.vcc -> VCC1.pin
    U2.vcc -> VCC1.pin
    U3.vcc -> VCC1.pin
}
```

### Use Cases

**Power distribution:**

```
connections {
    [U1, U2, U3, U4].vcc -> VCC1.pin
    [U1, U2, U3, U4].gnd -> GND1.pin
}
```

**Shared enable line:**

```
connections {
    [MEM1, MEM2, MEM3].cs -> MCU.chip_select
}
```

**Shared reset:**

```
connections {
    [U1, U2, U3].reset -> RESET_CTRL.out
}
```

## Bus Connections (`[0:N]`)

Bus connections wire a range of sequential pins between two instances in a single statement. This avoids repetitive individual pin connections for data buses.

### Syntax

```
connections {
    MCU.D[0:7] -> Connector.pins[0:7]
}
```

This connects `MCU.D0` to `Connector.pins0`, `MCU.D1` to `Connector.pins1`, and so on through index 7 -- eight connections total.

### When to Use Bus vs Individual Wires

Use bus connections when:
- Connecting data buses (D0-D7, A0-A15)
- Wiring parallel interfaces between ICs
- Connecting display data lines

Use individual wires when:
- Pins are not sequentially named
- The mapping is not one-to-one
- You need different routing for specific signals

### Examples

**8-bit data bus:**

```
connections {
    MCU.D[0:7] -> RAM.D[0:7]
}
```

**Address bus:**

```
connections {
    CPU.A[0:15] -> DECODER.A[0:15]
}
```

**Display interface:**

```
connections {
    DRIVER.RGB[0:23] -> LCD.DATA[0:23]
}
```

## Array Pin Access (`pin[N]`)

For parts with indexed pin arrays (connectors, IC packages), you can access individual pins by index:

```
connections {
    J1.pin[1] -> R1.p1
    J1.pin[2] -> R2.p1
    J1.pin[3] -> R3.p1
}
```

Array pin access is commonly used with connectors, headers, and DIP/QFP packages where pins are numbered rather than named:

```
connections {
    // Connector J1 wiring
    J1.pin[1] -> VCC1.pin           // Pin 1: power
    J1.pin[2] -> MCU.rx             // Pin 2: serial RX
    J1.pin[3] -> MCU.tx             // Pin 3: serial TX
    J1.pin[4] -> GND1.pin           // Pin 4: ground
}
```

## Via Waypoints

Via waypoints provide routing hints to the layout engine. They specify intermediate grid coordinates that a wire should pass through:

```
connections {
    Q1.c -> Q2.b via: (5, 4), (5, 10), (10, 10)
}
```

The wire from `Q1.c` to `Q2.b` will be routed through the grid points (5,4), (5,10), and (10,10) in order.

### When to Use Waypoints

- **Avoiding congestion**: Route wires around dense component areas
- **Aesthetic control**: Create clean, organized wire paths
- **Specific routing**: Force a wire through a particular corridor

### Grid Coordinates

Waypoints use the same grid coordinate system as `place:` directives. Each point is an `(x, y)` pair on the schematic grid:

```
connections {
    // Route around a component cluster
    U1.out -> U2.inp via: (20, 5), (20, 15), (30, 15)

    // Simple L-shaped route
    R1.p2 -> C1.p1 via: (10, 5)
}
```

## DRC Implications

The Design Rule Check (DRC) engine validates connections against electrical rules. Understanding which patterns trigger which rules helps you write correct circuits.

| Rule | Description | Trigger |
|------|-------------|---------|
| DRC-E001 | Unconnected pin | A pin has no connection statement |
| DRC-E002 | Power pin not on power net | A power pin connects to a non-power net |
| DRC-E003 | Ground pin not on ground net | A ground pin connects to a non-ground net |
| DRC-E004 | Output-to-output conflict | Two output pins connected to each other |
| DRC-E005 | Undriven input | An input pin has no driving output |

### Handling Unconnected Pins

If a pin is intentionally unconnected, use the `no_connect` directive to suppress DRC-E001:

```
connections {
    R1.p1 -> Q1.b
    Q1.c -> R2.p1
    Q1.e -> no_connect              // Intentionally floating
}
```

### Avoiding Common DRC Errors

**DRC-E004 -- Output conflict:**

```
// WRONG: Two outputs driving the same net
connections {
    U1.out -> net_a
    U2.out -> net_a                 // DRC-E004!
}

// CORRECT: Use tri-state or multiplexer
connections {
    U1.out -> MUX.a
    U2.out -> MUX.b
    MUX.out -> net_a
}
```

**DRC-E005 -- Undriven input:**

```
// WRONG: Input with no driver
connections {
    U1.inp -> R1.p1                 // R1.p1 is passive, not an output
}

// CORRECT: Ensure an output drives the input
connections {
    SENSOR.out -> R1.p1 -> U1.inp
}
```

## Complete Examples

### Simple LED Circuit

A basic circuit using only chain connections:

```
use std::passive::Resistor
use std::semiconductor::LED
use std::power::{VCC, GND}

module SimpleLED {
    instances {
        PWR: VCC
        R1: Resistor(value: 330)
        LED1: LED(color: red)
        GND1: GND
    }
    connections {
        PWR.pin -> R1.p1 -> LED1.a
        LED1.k -> GND1.pin
    }
}
```

### Power Distribution

Using bulk connections to distribute power across multiple ICs:

```
use std::power::{VCC, GND}
use std::passive::Capacitor
use std::digital::Buffer

module PowerDistribution {
    instances {
        VCC1: VCC
        GND1: GND
        U1: Buffer()
        U2: Buffer()
        U3: Buffer()
        // Decoupling capacitors
        C1: Capacitor(value: 100n)
        C2: Capacitor(value: 100n)
        C3: Capacitor(value: 100n)
    }
    connections {
        // Power rails via bulk connections
        [U1, U2, U3].vcc -> VCC1.pin
        [U1, U2, U3].gnd -> GND1.pin

        // Decoupling capacitors
        C1.p1 -> U1.vcc
        C1.p2 -> GND1.pin
        C2.p1 -> U2.vcc
        C2.p2 -> GND1.pin
        C3.p1 -> U3.vcc
        C3.p2 -> GND1.pin
    }
}
```

### Data Bus

Using bus connections for a parallel data interface:

```
use std::digital::{MCU, SRAM}
use std::power::{VCC, GND}

module DataBus {
    instances {
        CPU: MCU()
        MEM: SRAM()
        VCC1: VCC
        GND1: GND
    }
    connections {
        // 8-bit data bus
        CPU.D[0:7] -> MEM.D[0:7]

        // Address bus
        CPU.A[0:14] -> MEM.A[0:14]

        // Control signals
        CPU.we -> MEM.we
        CPU.oe -> MEM.oe
        CPU.cs -> MEM.cs

        // Power
        [CPU, MEM].vcc -> VCC1.pin
        [CPU, MEM].gnd -> GND1.pin
    }
}
```

### Complex Circuit -- All Connection Types

A circuit combining chain connections, port references, net references, bulk connections, bus connections, array pin access, and via waypoints:

```
use std::passive::{Resistor, Capacitor}
use std::semiconductor::{NPN, LED}
use std::digital::MCU
use std::power::{VCC, GND}
use std::connector::Header

module MixedCircuit {
    ports {
        data_in: input
        status_out: output
    }
    nets {
        vbus: power
        gnd_rail: ground
    }
    instances {
        VCC1: VCC
        GND1: GND
        MCU1: MCU()
        Q1: NPN()
        R1: Resistor(value: 10k)
        R2: Resistor(value: 330)
        C1: Capacitor(value: 100n)
        LED1: LED(color: green)
        J1: Header(pins: 4)
    }
    connections {
        // Power distribution via nets and bulk connections
        VCC1.pin -> vbus
        GND1.pin -> gnd_rail
        [MCU1, Q1].vcc -> vbus
        [MCU1, Q1].gnd -> gnd_rail

        // Decoupling
        C1.p1 -> vbus
        C1.p2 -> gnd_rail

        // Port references
        data_in -> MCU1.rx
        MCU1.status -> status_out

        // Chain connection with via waypoint
        MCU1.gpio0 -> R1.p1 -> Q1.b via: (15, 10)
        Q1.c -> R2.p1 -> LED1.a
        LED1.k -> gnd_rail

        // Array pin access for connector
        J1.pin[1] -> vbus
        J1.pin[2] -> MCU1.tx
        J1.pin[3] -> MCU1.rx
        J1.pin[4] -> gnd_rail

        // Bus connection
        MCU1.D[0:3] -> J1.pin[5:8]
    }
}
```

## Bundle Connections (`==`)

For modules that use **port bundles** (I2C, SPI, PowerRail, ...), connect two bundle-typed ports with `==` instead of `->`. The IR expands the bundle into one wire per signal, so downstream stages never see `==`.

```aelm
connections {
    MCU.i2c_out == SENSOR.i2c_in                // expands to sda + scl wires
    HUB.bus     == A.bus == B.bus == C.bus      // multi-drop chain
    MCU.i2c_out.scl -> DEBUG.probe              // pluck a single signal with `.signal` access
}
```

Full reference: [DSL Port Bundles](DSL-Port-Bundle) covers `bundle { }` declarations, `.signal` access, multi-drop, the `bundle.{TypeName}` astyle selector, and diagnostics `E_BUNDLE_001` – `E_BUNDLE_004`.

## Edge Style (`[...]`)

Append a trailing `[key: value, ...]` block to a connection -- after `via:` and before `note:` -- to change how that one connection is **drawn**. The block is presentation only: the netlist, DRC results and routing topology are identical with or without it, and editing just the block does not trigger a re-route.

```aelm
connections {
    SRC.out -> AMP.in
    AMP.out -> SRC.fb [line_style: dashed, arrowhead: triangle, label: "FB"]
    AMP.out -> LOAD.in via: (20, 4) [endcap: dot, line_width: 2]
}
```

| Key | Values | Effect |
|-----|--------|--------|
| `arrowhead` | `triangle`, `open`, `diamond`, `circle`, `none` | Marker at the end (`to`) of the connection |
| `arrowtail` | `triangle`, `open`, `diamond`, `circle`, `none` | Marker at the start (`from`) of the connection |
| `endcap` | `none`, `dot`, `tick`, `arrow` | Cap at the end of the wire |
| `line_style` | `solid`, `dashed`, `dotted` | Stroke pattern, applied to every segment of a bent route |
| `line_width` | number greater than 0 | Stroke width |
| `label` | string (`"\n"` for several lines) | Text near the route; `""` draws nothing |

The same keys work in the `[...]` block of a `flow { }` edge. A chain such as `A.x -> B.y -> C.z [line_style: dashed]` applies the block to every connection it expands to. A connection without a block renders exactly as before.

Mistakes are reported with `line:column` and a fix hint, and the block is then ignored (the connection is drawn as a plain wire):

| Code | Severity | Cause |
|------|----------|-------|
| `E_EDG_001` | error | Empty block `[]` |
| `E_EDG_002` | error | Unknown key (the hint lists the valid keys) |
| `E_EDG_003` | error | Unknown value for a known key (the hint lists the valid values) |
| `W_EDG_004` | warning | Key given twice (the last one wins) |
| `E_EDG_005` | error | `line_width` is zero or negative |
| `W_EDG_006` | warning | Style block on a `==` bundle connection; bundle wires use a fixed style, so the block has no effect |

The CLI, the VS Code extension (WASM), the language server and the MCP tools report and draw edge styles identically.

## Flow Edges vs. Electrical `->`

Inside `connections { }`, the `->` operator is always **electrical** -- it draws a wire between two electrical pins or ports. The same `->` glyph inside a `flow { }` block means a **flow edge** in a flow chart; it never expands to a wire. The two contexts are strictly separated, so AELM can enforce a pin-dotted endpoint inside `flow { }` is an error (`E_BD_002`).

See [DSL Block & Flow Diagrams](DSL-Block-Diagram) for the `flow { }` block, labelled edges (`->{yes}`), and the `flow_node(...)` primitive.

## See Also

- [DSL Overview](DSL-Overview) -- File types, document structure, and basic syntax
- [Module Definition](DSL-Module-Definition) -- Detailed syntax for defining modules
- [DSL Block & Flow Diagrams](DSL-Block-Diagram) -- `flow { }` edges and `stereotype:`
- [DSL Port Bundles](DSL-Port-Bundle) -- `bundle { }` and the `==` operator
- [Placement Hints](DSL-Placement-Hints) -- Controlling component placement on the grid
- [DRC Rules](DRC-Rules) -- Complete list of design rule checks
- [Circuit Patterns](Circuit-Patterns) -- Common circuit patterns and best practices
