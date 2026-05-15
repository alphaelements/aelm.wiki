> :book: [日本語版はこちら](ja-DSL-Block-Diagram)

# DSL Block & Flow Diagrams

AELM's DSL is not limited to electrical schematics. Starting with Phase 4.5 you can also author **block diagrams** and **flow charts** in the same `.aelm` file, mix them with real circuit parts, and hand them off to the same layout / render / LSP pipeline.

This page covers the DSL surface:

- The `stereotype:` module hint that switches render defaults
- The `block()` and `flow_node()` primitives
- The `flow { ... }` edge block and the `->` / `->{label}` operators
- Mixed-hierarchy models (circuit + block + flow in one module)
- Implementation-less blocks (interface stubs)
- Diagnostics `E_BD_001` – `E_BD_004`

See also: [Port Bundles](en-DSL-Port-Bundle) for the `==` bundle operator, [Symbol Templates](en-Stdlib-Symbols) for the 29 block / flow symbols, and [Circuit Patterns](en-Circuit-Patterns) for runnable examples.

> **⚠ Placement principle: block / flow diagrams are also author-placed.**
> `block()` and `flow_node()` follow the same rule as regular instances: **anchor a key instance at an absolute `place:`, then position the rest pin-relative.** See [DSL Placement Hints](en-DSL-Placement-Hints). Auto-layout is only a fallback when no hint is given. In particular, when a flow chart has a retry / back-branch edge, it is the author's responsibility to place the target node on a **lower row** (`place: ... (dx, dy)` with positive dy) so the edge does not slice through intermediate nodes — the layout / routing engine is not designed to work around missing placement.

## 1. The `stereotype:` Module Hint

`stereotype:` is a **render-default hint** placed at the top of a module. It never changes parse / IR / layout semantics — the layout engine will still solve the same graph — it only tells the renderer which visual lane and which default shapes to bias toward.

```aelm
module PowerOnFlow {
    stereotype: flow_chart

    instances {
        START: flow_node(shape: start, label: "Power On")
        DONE:  flow_node(shape: end,   label: "Done")
    }

    flow {
        START -> DONE
    }
}
```

Three values are accepted:

| Value          | Intended use                                                     | Default lane        |
|----------------|------------------------------------------------------------------|---------------------|
| `circuit`      | Classic electrical schematic (default if the line is omitted)    | electrical          |
| `block_diagram`| System-level block diagram                                       | block               |
| `flow_chart`   | Flow chart / state diagram                                       | flow                |

If `stereotype:` is missing the module behaves as if you had written `stereotype: circuit`. The keyword must appear **once**, before `instances { }` / `connections { }` / `flow { }`.

## 2. The `block()` Primitive

`block(...)` is an **abstract shape** instance. It has no part definition, no pins by default, and no electrical behaviour — it is purely a rendered box with an optional label. Use it to draw system-level subsystems whose internals are not yet (or will never be) modelled as real parts.

### 2.1 Syntax

```aelm
INSTANCE_NAME: block(shape: SHAPE, label: "TEXT") [ { ports { ... } } ]
```

- `shape:` — required. Must name one of the block shapes listed in [Symbol Templates §12.1](en-Stdlib-Symbols#block-diagram-symbols). Examples: `rect`, `rounded_rect`, `hexagon`, `cloud`, `cylinder`, `server`, `actor`, `antenna`, `oscillator_block`, …
- `label:` — optional string literal. Drawn as the node's display text (in place of the instance identifier). When omitted the instance identifier is drawn instead. The identifier remains the canonical reference name for `flow {}` edges, bundle taps, DRC messages, and reverse-sync.
- Any instance hint accepted by a regular `part` instance (`place:`, `rot:`, `mirror:`, `anchor:`, `lock:`, inline `style { }`) is accepted here too.
- An optional trailing body `{ ports { ... } }` declares an **interface** without any implementation (see §4).

> **Stage 1 limitations (#172).** The label is rendered with a fixed
> bounding box — long, multi-line, or wide-glyph labels can overflow
> the chosen `shape:`. Newline characters (`\n`) are ignored. Auto-fit
> (bbox expansion to the measured label) and multi-line wrapping are
> tracked as Stage 2 / Stage 3 of #172.

### 2.2 Example

```aelm
module SystemBlockDiagram {
    stereotype: block_diagram

    instances {
        MCU:    block(shape: rect,         label: "MCU")
        MEM:    block(shape: rounded_rect, label: "Memory")
        BUS:    block(shape: hexagon,      label: "Bus")
        RADIO:  block(shape: cloud,        label: "Cloud Service")
    }
}
```

Because `block()` produces no pins, you typically connect blocks via bundle ports (see §4 and [Port Bundles](en-DSL-Port-Bundle)) or via pin-less block-to-block flows drawn from a `flow {}` block.

## 3. The `flow_node()` Primitive and `flow { }` Block

`flow_node(...)` is the flow-chart counterpart of `block()`. It is kept deliberately distinct so the IR can tell "I am a flow symbol" from "I am a block symbol" without guessing from the shape name.

### 3.1 Syntax

```aelm
INSTANCE_NAME: flow_node(shape: SHAPE, label: "TEXT")
```

Valid `shape:` values: `start`, `end`, `process`, `decision`, `io`, `subprocess`, `connector`, `document`, `delay`, `manual` (the full catalog lives in [Symbol Templates §12.3](en-Stdlib-Symbols#flow-chart-symbols)).

`label:` is optional. When present it is drawn as the node's display text; when omitted the instance identifier is drawn. The identifier always remains the reference name used by `flow { A -> B }` edges and DRC messages.

> **Stage 1 limitations (#172).** Same constraints as the block primitive: the
> shape bounding box is fixed, so labels longer than the chosen `shape:`
> overflow the body. Newlines (`\n`) are ignored. bbox auto-fit and
> multi-line wrap are Stage 2 / Stage 3 follow-ups.

Using a `shape:` that belongs to the block vocabulary (e.g. `rect`) on a `flow_node()` — or vice-versa — raises `E_BD_004` (see §6).

### 3.2 The `flow { }` Block

Flow transitions live in a dedicated `flow { }` block, **separate from `connections { }`**. Inside a `flow { }` block, `->` is always a flow edge (never an electrical wire). Outside of `flow { }`, `->` is always electrical.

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

### 3.3 Chained Edges and Labels

- `A -> B -> C` — chained edge, equivalent to `A -> B` and `B -> C`.
- `A ->{label} B` — attach a label to the single arrow that immediately follows `A`. The label is the `yes` / `no` / text drawn next to the arrow tip.
- Labels can be either a bare identifier (`->{yes}`) or a string literal (`->{"5 ms"}`).

Pin-dotted endpoints (`A.pin -> B`) are **not** allowed inside `flow { }` — diagnostic `E_BD_002` will fire (see §6).

## 4. Mixed Hierarchy

`part`, `block()`, and `flow_node()` can all live in the same `instances { }` block. The layout engine places each in the appropriate lane (electrical / block / flow); the three lanes are separated visually but share one coordinate system.

This example is available as a runnable sample at `examples/mixed-hierarchy.aelm`:

```aelm
part Resistor {
    pins {
        a: passive @1
        b: passive @2
    }
    symbol: resistor
}

module MixedHierarchy {
    stereotype: block_diagram

    instances {
        // Classic circuit part
        R1: Resistor

        // Block-diagram abstract shapes
        MCU:  block(shape: rect,         label: "MCU")
        MEM:  block(shape: rounded_rect, label: "Memory")
        BUS:  block(shape: hexagon,      label: "Bus")

        // Flow-chart nodes
        BOOT: flow_node(shape: start,   label: "Boot")
        INIT: flow_node(shape: process, label: "Init Peripherals")
        IDLE: flow_node(shape: end,     label: "Idle Loop")
    }

    connections {
        R1.a -> R1.b          // electrical only
    }

    flow {
        BOOT -> INIT -> IDLE  // flow only
    }
}
```

## 5. Implementation-less Blocks (Interface Stubs)

A `block()` instance may declare a `ports { }` body to publish an external interface without committing to an implementation. This is the **interface stub** pattern:

```aelm
MCU: block(shape: rect, label: "MCU") {
    ports {
        i2c_bus: I2C out
        vcc:     power in
        gnd:     ground in
    }
}
```

Such a stub:

- Can be referenced from `connections { }` and from `==` bundle connections (see [Port Bundles](en-DSL-Port-Bundle)).
- Does **not** need a matching `module` or `part` definition at design time — the LSP F12 "Go to Definition" shows a friendly "no implementation yet" status instead of a hard error, so you can sketch a system before filling it in.
- Is eligible for drill-down once a matching module is defined. See [Breadcrumb Navigation](en-Editor-Breadcrumb).

### 5.1 Connecting Blocks With `bundles { }` (Single-Line Bundles)

Block-diagram authors usually want a bundle between two blocks to render as **one** thick line, not as the N per-signal wires produced by the electrical-level expansion. Put the `==` connection inside a dedicated `bundles { }` block to skip expansion:

```aelm
module Top {
    stereotype: block_diagram

    instances {
        MCU:    block(shape: rect,   label: "MCU")    { ports { bus: I2C out } }
        SENSOR: block(shape: sensor, label: "Sensor") { ports { bus: I2C in } }
    }

    bundles {
        MCU.bus == SENSOR.bus       // one thick bundle line, not 2 signal wires
    }
}
```

- `bundles { }` keeps each `==` link as a single bundle-level connection. No `bus_sda` / `bus_scl` sub-wires are routed; the renderer draws one 0.4 mm line with the bundle's `bundle_marker` / color.
- The equivalent written as `connections { MCU.bus == SENSOR.bus }` would flatten to per-signal wires, which is the correct choice when you are editing the electrical layer of the same bundle.
- A module may have both `connections { }` and `bundles { }` at the same time — use `connections { }` for electrical wires and `flow { }` edges, and `bundles { }` for block-diagram-level bundle handshakes.

See [Port Bundles §5](en-DSL-Port-Bundle#5-bundles---keep-the-bundle-as-one-line) for the full comparison table.

## 6. Diagnostics (`E_BD_001` – `E_BD_004`)

| Code       | Severity | Trigger                                                                                                               |
|------------|----------|-----------------------------------------------------------------------------------------------------------------------|
| `E_BD_001` | Error    | `stereotype:` value is not one of `circuit` / `block_diagram` / `flow_chart`.                                         |
| `E_BD_002` | Error    | A pin-dotted endpoint (`A.pin -> B`) appears inside a `flow { }` block. Flow edges must be instance-to-instance.      |
| `E_BD_003` | Error    | `block()` / `flow_node()` omits the required `shape:` argument, or the argument value is empty.                       |
| `E_BD_004` | Error    | `shape:` names an unknown template, or mixes the two vocabularies (block shape on `flow_node()`, flow shape on `block()`). |

All four diagnostics are raised during IR construction and surface in the Problems panel / CLI `aelm check`. Fix the DSL at the source; the renderer skips any instance that still has an `E_BD_*` error.

## 7. Current Limitations

- Block-to-block connections that are **not** via bundle ports (i.e. pin-less `block() -> block()` wiring) are drawn by the flow lane only — if you need electrical semantics, declare real pins via a `ports { }` body on the block stub and wire with `==`.
- `stereotype:` affects defaults only; it does not force a lane. A block-diagram module may still contain `connections { }` and a flow-chart module may still contain `instances` of real parts.

## 8. See Also

- [Port Bundles](en-DSL-Port-Bundle) — `bundle { }`, `==`, multi-drop
- [Symbol Templates](en-Stdlib-Symbols) — the 19 block + 10 flow built-in symbols
- [Breadcrumb Navigation](en-Editor-Breadcrumb) — drill-down UX for hierarchical block diagrams
- [Circuit Patterns](en-Circuit-Patterns) — end-to-end examples
- [Module Definition](en-DSL-Module-Definition) — full module syntax
