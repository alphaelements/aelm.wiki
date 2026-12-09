# DSL Overview

> :book: [日本語版はこちら](ja-DSL-Overview)

AELM uses a text-based Domain-Specific Language (DSL) to describe electronic circuits. This page provides an overview of the DSL's file types, document structure, and basic syntax.

## File Types

AELM projects consist of four file types:

| Extension | Purpose | Description |
|-----------|---------|-------------|
| `.aelm` | Circuit source | Main circuit files containing part definitions and module definitions |
| `.alib` | Part library | Reusable part definitions, same syntax as `.aelm` but intended for sharing across projects |
| `.astyle` | Stylesheet | CSS-like syntax for visual customization of schematic rendering |
| `.aproj` | Project config | Project-level configuration including grid settings, routing options, defaults, and DRC rules |

### `.aelm` -- Circuit Source Files

The primary file type. Each `.aelm` file can contain `use` statements, `part` definitions, and `module` definitions. A typical project has one or more `.aelm` files that define the circuit.

### `.alib` -- Part Library Files

Library files use the same syntax as `.aelm` files, but are designed to hold reusable part definitions. The standard library (`std::`) is distributed as `.alib` files. You can also create your own libraries to share parts across projects.

### `.astyle` -- Stylesheet Files

Stylesheet files use a CSS-like syntax to control the visual appearance of schematics. Styles can target parts, wires, labels, and other visual elements by type or by name.

### `.aproj` -- Project Configuration

The project configuration file uses a JSON-like syntax to define project-wide settings such as grid size, routing algorithm parameters, default values, and Design Rule Check (DRC) thresholds.

## Document Structure

An `.aelm` file consists of three sections, all optional:

1. **`use` statements** -- Import parts from libraries
2. **`part` definitions** -- Define component templates
3. **`module` definitions** -- Define circuit blocks with instances and connections

Here is a complete example:

```
// Import from standard library
use std::passive::Resistor
use std::power::{VCC, GND}

// Custom part definition
part CustomSensor {
    params {
        threshold: Volt = 2.5
    }
    pins {
        vcc: power @1
        gnd: ground @2
        out: output @3
    }
    symbol: ic(left: 1, right: 1, top: 1)
}

// Circuit module
module SensorBoard {
    instances {
        S1: CustomSensor(threshold: 3.3)
        R1: Resistor(value: 10k)
        PWR: VCC
        GND1: GND
    }
    connections {
        PWR.pin -> S1.vcc
        S1.gnd -> GND1.pin
        S1.out -> R1.p1
    }
}
```

## Use Statements (Imports)

The `use` statement imports part definitions from libraries.

### Single Import

```
use std::passive::Resistor
```

### Group Import

Import multiple parts from the same category using braces:

```
use std::passive::{Resistor, Capacitor, Inductor}
```

### Path Structure

Import paths follow the structure:

```
library_name::category::PartName
```

- **`library_name`** -- The library to import from (e.g., `std` for the standard library)
- **`category`** -- A grouping within the library (e.g., `passive`, `power`, `semiconductor`)
- **`PartName`** -- The specific part to import (PascalCase)

The standard library uses the `std::` prefix. Custom libraries use their own namespace.

## Comments

### Line Comments

Use `//` for single-line comments:

```
// This is a line comment
R1: Resistor(value: 10k)  // Inline comment
```

### Documentation Comments

Use `///` for documentation comments. These are displayed in LSP hover tooltips:

```
/// Pull-up resistor for I2C SDA line
R1: Resistor(value: 4.7k)
```

## Naming Conventions

| Element | Convention | Examples |
|---------|-----------|----------|
| Part names | PascalCase | `Resistor`, `OpAmpCircuit`, `CustomSensor` |
| Module names | PascalCase | `SensorBoard`, `PowerSupply` |
| Instance names | UPPER_SNAKE_CASE or PascalCase | `R1`, `Q1`, `AMP1`, `GND1` |
| Port/pin names | snake_case or UPPER | `vcc`, `gnd`, `p1`, `VCC`, `GND` |

## Indentation and Formatting

- Use **4 spaces** for indentation (never tabs)
- Run `aelm fmt` to auto-format your `.aelm` and `.alib` files
- `rot:` and `place:` are instance-level properties, not placed inside `()`

```
module Example {
    instances {
        R1: Resistor(value: 10k)
            rot: 90
            place: (10, 20)
    }
}
```

## See Also

- [Getting Started](Getting-Started) -- Quick start guide for your first circuit
- [Part Definition](DSL-Part-Definition) -- Detailed syntax for defining parts
- [Module Definition](DSL-Module-Definition) -- Detailed syntax for defining modules
- [Notes](en-DSL-Notes) -- Phase 1 annotation layer (text)
- [Math](en-DSL-Math) -- Phase 3 annotation layer (LaTeX typesetting)
- [Plot](en-DSL-Plot) -- Phase 4 annotation layer (data plots / function traces)
- [Timing](en-DSL-Timing) -- Digital timing charts (`timing {}`: waveforms, edges, SPI/I2C/UART protocol encoding)
