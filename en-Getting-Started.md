> [!NOTE]
> [日本語版はこちら](ja-Getting-Started)

# Getting Started with Aelm

<img src="images/aelm-logo-text.svg" alt="Aelm Logo" width="200">

## 1. What is Aelm?

Aelm (**A**gent-native **E**lectronic **L**ayout **M**arkup) is a **text-based electronic circuit schematic editor**. Instead of dragging and dropping components in a graphical tool, you write your circuits as code in `.aelm` files and Aelm renders them as professional-quality schematic diagrams.

Key features:

- **Circuits as code** -- version-controllable, diffable, reviewable
- **VSCode extension** with live preview -- edit on the left, see the schematic update on the right
- **Standard library** of common electronic components (resistors, capacitors, LEDs, ICs, etc.)
- **Design Rule Checks (DRC)** catch wiring mistakes before they reach the board

## 2. File Types

Aelm uses four file types:

| Extension | Purpose |
|-----------|---------|
| `.aelm`   | Circuit source files -- your schematic designs |
| `.alib`   | Part library files -- reusable component definitions |
| `.astyle` | Style/theme files -- control colors, fonts, line widths |
| `.aproj`  | Project configuration -- organize multi-file designs |

You will spend most of your time editing `.aelm` files. The standard library provides `.alib` files so you rarely need to define common parts yourself.

## 3. Your First Circuit -- LED Driver

Let's build a simple LED driver circuit: a power supply drives current through a resistor and an LED to ground. This is the "Hello, World!" of electronics.

Create a file called `led_driver.aelm` and add the following:

```aelm
// My first Aelm circuit -- LED driver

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

part LED {
    pins {
        a: passive @1
        k: passive @2
    }
    symbol: led
}

part VCC {
    pins {
        pin: passive @1
    }
    symbol: power_flag
}

part GND {
    pins {
        pin: passive @1
    }
    symbol: gnd_flag
}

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

> **About `symbol:`** — `resistor`, `led`, `power_flag`, `gnd_flag` are **built-in symbol templates** shipped with the Aelm binary. They are always available without a `use` statement. See [Stdlib-Symbols](en-Stdlib-Symbols) for the full 35-symbol catalog. The `stdlib` *parts* (imported via `use std::...`) are thin wrappers that bundle these built-in symbols with pre-declared pin names and footprints — useful when you don't want to re-type the part definitions above.

![en-Getting-Started example 0](images/en-Getting-Started_0.svg)

### Understanding the Code

#### `part` blocks -- Defining Components

Each `part` block defines an electronic component type:

```
part Resistor {
    params {
        value: Ohm = 10k       // Parameter with unit and default value
    }
    pins {
        p1: passive @1          // Pin name, electrical type, pin number
        p2: passive @2
    }
    symbol: resistor        // Which symbol to draw
}
```

- **`params`** -- Component parameters like resistance, capacitance, or voltage. Each has a name, unit, and optional default value.
- **`pins`** -- The physical connection points. Each pin has a name, an electrical type, and a pin number (`@N`).
- **`symbol`** -- Selects the graphical symbol used when rendering the schematic.

#### Electrical Types

Pin electrical types enable Design Rule Checks:

| Type      | Meaning                           | Example              |
|-----------|-----------------------------------|----------------------|
| `passive` | Bidirectional passive connection  | Resistor lead        |
| `input`   | Signal input                      | Op-amp non-inverting |
| `output`  | Signal output                     | Op-amp output        |
| `power`   | Power supply pin                  | VCC                  |
| `ground`  | Ground reference                  | GND                  |

#### `module` blocks -- Building Circuits

A `module` brings components together into a circuit:

```
module LedDriver {
    instances {
        R1: Resistor(value: 330)    // Instance name: PartType(parameters)
        D1: LED                     // No parameters needed
        PWR: VCC
        GND1: GND
    }
    connections {
        PWR.pin -> R1.p1            // VCC to resistor input
        R1.p2 -> D1.a              // Resistor output to LED anode
        D1.k -> GND1.pin           // LED cathode to ground
    }
}
```

- **`instances`** -- Create named instances of parts. Override default parameter values in parentheses.
- **`connections`** -- Wire pins together using the `->` operator. Each connection specifies `InstanceName.pin_name`.

The `->` operator chains connections left to right, forming a readable signal flow: power flows from VCC through R1, through D1, and down to GND.

## 4. Using the Standard Library

Defining every part from scratch would be tedious. Aelm ships with a standard library of common components. Use `use` statements to import them:

```
use std::passive::{Resistor, Capacitor}
use std::semiconductor::LED
use std::power::{VCC, GND}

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

This produces the same circuit as before, but in fewer lines. The standard library covers:

- **`std::passive`** -- Resistor, Capacitor, Inductor, etc.
- **`std::semiconductor`** -- LED, Diode, NPN, PNP, NMOS, PMOS, etc.
- **`std::power`** -- VCC, GND, and other power symbols
- **`std::ic`** -- Common integrated circuits

## 5. Next Steps

Now that you have built your first circuit, explore these topics to go further:

- [DSL Overview](DSL-Overview) -- Full language reference
- [DSL Part Definition](DSL-Part-Definition) -- Advanced part definitions with parameters, pin groups, and custom symbols
- [DSL Module Definition](DSL-Module-Definition) -- Hierarchical modules, buses, and layout control
- [DSL Connections](DSL-Connections) -- Connection syntax, buses, net labels, and advanced wiring

---

## See Also

- [DSL Overview](DSL-Overview)
- [DSL Part Definition](DSL-Part-Definition)
- [DSL Module Definition](DSL-Module-Definition)
- [DSL Connections](DSL-Connections)
