> 📖 [日本語版はこちら](../ja/DSL-Expressions-Values)

# DSL Expressions & Values

## 1. Overview

The Aelm DSL supports a variety of value types and expressions for specifying component parameters, constraints, and documentation. This page covers literal types, SI value notation, parameter types, arithmetic expressions, and comment styles.

## 2. Literal Types

### Integer

Plain integer values without a decimal point.

```aelm
pin_count: Integer = 8
gain: Integer = 100
resistance: Ohm = 330
```

### Float

Floating-point values with a decimal point.

```aelm
value: Ohm = 4.7k
tolerance: Percent = 0.1
ratio: Float = 2.5
```

### String

Double-quoted string values used for footprint names, descriptions, and other textual data.

```aelm
footprint: String = "0603"
description: String = "Chip resistor"
manufacturer: String = "Yageo"
```

### Boolean (`.astyle` only)

Boolean values are used exclusively in style files (`.astyle`), not in circuit definition files.

```
show_value: true
show_refdes: false
```

## 3. SI Value Notation

Aelm supports engineering notation with SI prefixes directly attached to numeric values. No space is required between the number and the prefix.

### Prefix Table

| Prefix | Name  | Multiplier | Example          |
|--------|-------|------------|------------------|
| `G`    | Giga  | 10^9       | `2.4G` = 2.4 GHz |
| `M`    | Mega  | 10^6       | `50M` = 50 MHz   |
| `k`    | Kilo  | 10^3       | `4.7k` = 4700     |
| `m`    | Milli | 10^-3      | `100m` = 0.1      |
| `u`    | Micro | 10^-6      | `10u` = 0.00001   |
| `n`    | Nano  | 10^-9      | `100n` = 1e-7     |
| `p`    | Pico  | 10^-12     | `22p` = 2.2e-11   |

### Unit Suffixes

Unit suffixes may follow SI prefixes to improve readability. They do not change the numeric value but provide context for the parameter type.

| Suffix | Unit       | Example            |
|--------|------------|--------------------|
| `Hz`   | Hertz      | `50MHz`, `2.4GHz`  |
| `V`    | Volts      | `3.3V`, `12V`      |
| `A`    | Amperes    | `100mA`, `2A`      |
| `W`    | Watts      | `250mW`, `1W`      |
| `mm`   | Millimeters| `2.54mm`, `0.5mm`  |

### Examples

```aelm
params {
    value: Ohm = 4.7k       // 4700 ohms
    capacitance: Farad = 100n  // 100 nanofarads
    frequency: Hertz = 50MHz   // 50 megahertz
    voltage: Volt = 3.3V       // 3.3 volts
    current: Ampere = 20mA     // 20 milliamperes
    pitch: Length = 2.54mm     // 2.54 millimeters
}
```

## 4. Parameter Types

Aelm defines 12 parameter types, divided into SI types (with physical dimensions) and dimensionless types.

### SI Types

| Type    | Physical Quantity | Typical Values       |
|---------|-------------------|----------------------|
| `Ohm`   | Resistance       | `10k`, `4.7M`, `100` |
| `Farad` | Capacitance      | `100n`, `10u`, `22p` |
| `Henry` | Inductance       | `10u`, `100n`, `1m`  |
| `Hertz` | Frequency        | `50MHz`, `2.4GHz`    |
| `Volt`  | Voltage          | `3.3V`, `5V`, `12V`  |
| `Ampere`| Current          | `20mA`, `1A`, `500u` |
| `Watt`  | Power            | `250mW`, `1W`, `5W`  |

### Dimensionless Types

| Type      | Description              | Typical Values          |
|-----------|--------------------------|-------------------------|
| `Float`   | Floating-point number    | `2.5`, `0.707`          |
| `Percent` | Percentage value         | `1`, `5`, `0.1`         |
| `Length`  | Physical length          | `2.54mm`, `0.5mm`       |
| `Integer` | Whole number             | `8`, `16`, `100`        |
| `String`  | Text value               | `"0603"`, `"SOT-23"`    |

### Usage in Part Definitions

```aelm
part BandpassFilter {
    params {
        center_freq: Hertz = 10MHz
        bandwidth: Hertz = 1MHz
        impedance: Ohm = 50
        insertion_loss: Float = 3.0
    }
}
```

## 5. Arithmetic Expressions

Parameter values support basic arithmetic with the operators `+`, `-`, `*`, and `/`. Parentheses can be used to control evaluation order.

### Operator Precedence

| Precedence | Operators | Associativity |
|------------|-----------|---------------|
| 1 (highest)| `*`, `/`  | Left-to-right |
| 2 (lowest) | `+`, `-`  | Left-to-right |

### Examples

```aelm
params {
    value: Ohm = 10k * 2        // 20k ohms
    total: Farad = 100n + 47n   // 147 nanofarads
    half: Volt = 5V / 2         // 2.5 volts
    adjusted: Ohm = (4.7k + 1k) * 3  // 17.1k ohms
}
```

Arithmetic expressions are evaluated at parse time. Both operands must have compatible types.

## 6. Documentation Comments

Triple-slash (`///`) comments are **documentation comments**. Their content is displayed in LSP hover tooltips and auto-completion previews within the VSCode extension.

```aelm
/// 100 ohm current-limiting resistor for LED
/// Limits current to 20mA at 5V supply
part CurrentLimiter {
    params {
        /// Resistance value for current limiting
        value: Ohm = 100
    }
    pins {
        /// Connect to voltage source
        p1: passive @1
        /// Connect to LED anode
        p2: passive @2
    }
    symbol: two_terminal
}
```

Documentation comments must appear **immediately before** the item they document (part, param, pin, module, etc.) with no blank lines in between.

### What Gets Documented

| Item       | Hover Shows                        |
|------------|------------------------------------|
| `part`     | Part description + param summary   |
| `param`    | Parameter description + type + default |
| `pin`      | Pin description + direction        |
| `module`   | Module description                 |

## 7. Line Comments

Standard line comments use double-slash (`//`). They are ignored by the parser and **not** shown in LSP features.

```aelm
// This is a regular comment -- invisible to LSP
R1: Resistor(value: 10k)  // inline comment
```

Use `//` for implementation notes and `///` for user-facing documentation.
