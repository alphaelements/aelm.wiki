> :book: [日本語版はこちら](ja-DSL-Port-Bundle)

# DSL Port Bundles

A **bundle** groups several related signals (`sda` + `scl` for I2C, `tx` + `rx` + `gnd` for UART, a `vcc`/`gnd` pair for a power rail, etc.) into a single logical port type. You declare the bundle once, use it as a port type, and connect two bundle-typed ports with the `==` operator — the IR expands the bundle into per-signal wires automatically.

This page covers:

- The top-level `bundle { }` declaration
- Using a bundle as a module / block port type
- The `==` bundle connection operator (expanded per signal)
- The `bundles { }` module block (kept as a single thick line at block-diagram level)
- Multi-drop expansion
- `.astyle` integration via `bundle_marker`
- Diagnostics `E_BUNDLE_001` – `E_BUNDLE_004`

See also: [Block & Flow Diagrams](en-DSL-Block-Diagram) for `block()` stubs that typically publish bundle ports, and [Style Reference](en-Style-Reference) for `bundle_marker` styling.

## 1. The `bundle { }` Declaration

A `bundle` is declared at the **top level** of a `.aelm` or `.alib` file, alongside `part` / `module`. It has a PascalCase type name and a `signals { }` body listing the signals and their per-signal direction.

```aelm
bundle I2C {
    signals {
        sda: bidirectional
        scl: output
    }
}
```

### 1.1 Signal Directions

Each signal inside `signals { }` uses one of the standard electrical directions:

| Direction       | Meaning                                                         |
|-----------------|-----------------------------------------------------------------|
| `input`         | Signal flows into the module that declares the bundle port.     |
| `output`        | Signal flows out.                                               |
| `bidirectional` | Tri-state / open-drain. No direction conflict with itself.      |
| `passive`       | No direction (e.g. analog reference).                           |
| `power`         | Power rail carrying energy, not signal.                         |
| `ground`        | Ground reference.                                               |

Directions are evaluated **relative to the module that declares the bundle as an `in` port**. When the same bundle is declared with `out`, directions flip automatically.

### 1.2 Optional Style Block

A bundle may carry a `style { }` block that sets visual defaults for every connection drawn with this bundle type:

```aelm
bundle I2C {
    signals {
        sda: bidirectional
        scl: output
    }
    style {
        line_width: 2.0
        color: "#2288cc"
        bundle_marker: slash
    }
}
```

Supported keys: `line_width`, `color`, `label_position` (`start` | `middle` | `end`), `bundle_marker` (`none` | `hash` | `slash`), `show_signal_labels`.

These defaults can still be overridden by `.astyle` `bundle.I2C { ... }` selectors at render time — see [Style Reference](en-Style-Reference).

### 1.3 Parametric Bundles

A bundle may take parameters, written like module parameters:

```aelm
bundle PowerRail(voltage: Volt = 3.3) {
    signals {
        vcc: power
        gnd: ground
    }
}
```

Instances of the bundle port pass parameter values at connection time in the usual way.

## 2. Using a Bundle as a Port Type

Any place that accepts an electrical port type (`in` / `out` / `inout`) accepts a bundle type reference too. The parser cannot tell at parse time whether the identifier names a bundle or a primitive electrical type; validation happens in IR.

```aelm
module SensorMCU {
    ports {
        i2c_host: I2C out       // bundle port, outgoing direction
        vcc:      power in
        gnd:      ground in
    }
    // ... instances / connections
}
```

An interface-only `block()` stub can do the same — see [Block & Flow Diagrams §5](en-DSL-Block-Diagram#5-implementation-less-blocks-interface-stubs):

```aelm
MCU: block(shape: rect, label: "MCU") {
    ports {
        i2c_bus: I2C out
    }
}
```

## 3. The `==` Bundle Connection Operator

Inside `connections { }`, connect two bundle-typed endpoints with `==` instead of `->`:

```aelm
connections {
    MCU.i2c_bus == SENSOR.i2c_host
}
```

At IR time this single statement is **expanded** into one ordinary `->` wire per signal in the bundle:

```aelm
// after expansion (conceptual — not re-parsed)
MCU.i2c_bus_sda -> SENSOR.i2c_host_sda
MCU.i2c_bus_scl -> SENSOR.i2c_host_scl
```

The synthesised pin names follow the pattern `<bundle_port>_<signal>`. Downstream stages (netlist, DRC, renderer) never see `==` — they only see regular wires.

### 3.1 Accessing a Single Signal

If you need one signal out of a bundle (e.g. to expose `scl` to a debug header), use `.signal` access with `->`:

```aelm
connections {
    MCU.i2c_bus.scl -> DEBUG.pin[1]
}
```

If the signal name is not declared in the bundle definition, diagnostic `E_BUNDLE_004` is raised.

### 3.2 Chained `==`

Like `->`, the `==` operator chains:

```aelm
connections {
    HOST.bus == HUB.upstream == TARGET.downstream
}
```

Two or more endpoints are required — a lone `==` on a pair of non-bundle pins would be parsed as an ordinary chain, so keep `==` for bundle ports only.

## 4. Multi-Drop Expansion

A bundle-typed connection naturally supports multi-drop because every signal in the bundle is expanded into one net:

```aelm
connections {
    HOST.i2c == SENSOR1.i2c == SENSOR2.i2c == SENSOR3.i2c
}
```

Each signal (`sda`, `scl`) becomes a shared net across all four endpoints. If any signal on the bus is declared `output` on more than one endpoint, `E_BUNDLE_002` fires on the conflict.

## 5. `bundles { }` Block — Keep the Bundle as One Line

Putting a `==` connection inside `connections { }` triggers per-signal expansion: the renderer sees **N parallel thin wires** (one per signal). That is the right picture when you are authoring an electrical schematic and want to reason about every signal.

At the **block-diagram** level the author usually wants the opposite: one thick line that represents the bundle as a whole, with no per-signal wires drawn. For that case, write the same `==` connection inside a dedicated `bundles { }` block instead of `connections { }`:

```aelm
module Top {
    stereotype: block_diagram

    instances {
        M: Master place: (0, 0)
        S: Slave  place: M.bus(6, 0)
    }

    // Block-diagram-level bundle connection: kept as a single visual line,
    // NOT expanded to per-signal wires.
    bundles {
        M.bus == S.bus
    }
}
```

### 5.1 How `bundles { }` Differs From `connections { }`

| | `connections { A.bus == B.bus }` | `bundles { A.bus == B.bus }` |
|---|---|---|
| Bundle expansion pass | Runs — splits into per-signal `Wire` connections | **Skipped** — kept as one `Bundle`-operator link |
| Module hierarchical ports | Flattened to one pin per signal (`bus_sda`, `bus_scl`) | Left as the single bundle pin (`bus`) — when the module's `stereotype:` is `block_diagram` |
| Rendered wires | N parallel thin signal wires | One thick 0.4 mm line with the bundle style (`bundle_marker`, color) |
| Downstream DRC / netlist | Sees every signal separately | Sees one bundle-level link; per-signal analysis is deferred to the lower-level schematic |

In other words: `connections { == }` is the **electrical schematic** lens, `bundles { == }` is the **block diagram** lens. Both may coexist in the same file — the block-diagram module exposes the bundle as one line, and a more detailed child module can expand the same bundle with `connections { == }`.

### 5.2 When to Use Which

- Use `connections { A.bus == B.bus }` when you are authoring an electrical-level schematic and want every signal routed and DRC-checked individually.
- Use `bundles { A.bus == B.bus }` when you are authoring a `stereotype: block_diagram` module and want the bundle to render as a single thick line between two block instances. The child module that implements the block may keep its own `connections { == }` for the detailed schematic.

`bundles { }` content still honours `bundle_marker` / `line_width` / `color` from the bundle's own `style { }` and from any `.astyle` `bundle.I2C { ... }` selector, so the thick line matches the rest of your design system.

### 5.3 Restrictions

- `bundles { }` only accepts bundle connections (`==`). A plain `->` wire inside `bundles { }` is a parse error — write those in `connections { }`.
- The block-diagram single-line rendering requires the top-level module to declare `stereotype: block_diagram`; otherwise the registry still flattens bundle ports for wire-level authoring compatibility.

## 6. `.astyle` Integration

`.astyle` files can override bundle-level visuals with a dedicated `bundle.{TypeName}` selector:

```astyle
bundle.I2C {
    stroke_color: #2288cc;
    line_width: 2.0mm;
    bundle_marker: hash;
}

bundle.PowerRail {
    stroke_color: #cc3333;
    bundle_marker: slash;
}
```

Supported keys on a bundle selector:

| Key                 | Values                                   | Effect                                         |
|---------------------|------------------------------------------|------------------------------------------------|
| `stroke_color`      | hex color                                | Bundle line color                              |
| `line_width`        | length (`mm`)                            | Bundle line thickness                          |
| `bundle_marker`     | `none` \| `hash` \| `slash`              | Bus-line marker drawn across the connection   |
| `label_position`    | `start` \| `middle` \| `end`             | Where the bundle type label is drawn          |
| `show_signal_labels`| `true` \| `false`                        | Whether per-signal labels are rendered        |

When `bundle_marker: hash` is set, the renderer additionally stamps `/N` (where N is the signal count) next to the marker — matching the VHDL / Verilog convention.

## 7. Diagnostics (`E_BUNDLE_001` – `E_BUNDLE_004`)

| Code           | Severity | Trigger                                                                                                      |
|----------------|----------|--------------------------------------------------------------------------------------------------------------|
| `E_BUNDLE_001` | Error    | A bundle connection endpoint does not actually have a bundle-typed port matching the other side.             |
| `E_BUNDLE_002` | Error    | Direction conflict after expansion (e.g. two `output` signals driving the same net, two `power` rails shorted). |
| `E_BUNDLE_003` | Error    | The two ends of `==` reference different bundle types (e.g. `I2C == SPI`).                                   |
| `E_BUNDLE_004` | Error    | `.signal` access names a signal that is not declared in the bundle definition.                               |

Each diagnostic is raised during bundle expansion and attaches to the offending `==` connection's source span, so the Problems panel points you straight at the bad line.

## 8. Complete Example

```aelm
bundle I2C {
    signals {
        sda: bidirectional
        scl: output
    }
    style {
        line_width: 2.0
        bundle_marker: slash
    }
}

module SensorHub {
    stereotype: block_diagram

    instances {
        MCU:    block(shape: rect, label: "MCU") {
            ports {
                i2c_out: I2C out
            }
        }
        SENSOR: block(shape: sensor, label: "Temp Sensor") {
            ports {
                i2c_in:  I2C in
            }
        }
        DEBUG:  block(shape: rect, label: "Debug Header") {
            ports {
                probe: output out
            }
        }
    }

    connections {
        MCU.i2c_out == SENSOR.i2c_in       // full bundle
        MCU.i2c_out.scl -> DEBUG.probe     // pluck scl for the logic analyzer
    }
}
```

## 9. Current Limitations

- Standard-library bundle definitions (`PowerRail`, `I2C`, `SPI`, `UART`, `CAN`, `USB2`, `Ethernet`, `ResetLine`, `ClockBus`, `DualRail`) are not yet shipped in `stdlib/`. Author your own bundle definitions for now.
- Parametric bundles currently accept parameter declarations, but no built-in bundles make use of them yet.

## 10. See Also

- [Block & Flow Diagrams](en-DSL-Block-Diagram) — `block()` stubs that publish bundle ports
- [Connections](en-DSL-Connections) — the electrical `->` operator and other connection syntaxes
- [Style Reference](en-Style-Reference) — `bundle.{TypeName}` selectors
- [Breadcrumb Navigation](en-Editor-Breadcrumb) — F12 "Go to Definition" on a bundle
