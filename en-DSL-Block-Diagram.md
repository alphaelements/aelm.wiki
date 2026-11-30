> :book: [日本語版はこちら](ja-DSL-Block-Diagram)

# DSL Block & Flow Diagrams

AELM's DSL is not limited to electrical schematics. Starting with Phase 4.5 you can also author **block diagrams** and **flow charts** in the same `.aelm` file, mix them with real circuit parts, and hand them off to the same layout / render / LSP pipeline.

This page covers the DSL surface:

- The `stereotype:` module hint that switches render defaults
- The `block()` and `flow_node()` primitives, plus block `items { }`
- The `flow { ... }` edge block, the `->` / `->{label}` operators, and `Block.Item` sub-item endpoints
- Mixed-hierarchy models (circuit + block + flow in one module)
- Implementation-less blocks (interface stubs)
- Diagnostics `E_BD_001` – `E_BD_007`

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

### 2.3 Inner Items (`items { }`)

A `block()` body may declare an `items { }` list of inner sub-components. Each item is rendered as a text row inside the block body, below a horizontal separator under the label — the same shape used by UML class diagrams. The block automatically grows (taller for more rows, wider for longer item names) so all items fit.

```aelm
IR: block(shape: rect, label: "aelm-ir") {
    items {
        ModuleDef
        InstanceDef
        ConnectionDef
        PinDef
    }
}
```

- Each item is a bare identifier (PascalCase or snake_case) **or** a quoted string literal, one per line.
- `items { }` and `ports { }` can both appear in the same block body, in any order.
- Items are render-only metadata. They do not create pins and do not participate in DRC. Their sole purpose is to make a block's internal structure visible and to serve as flow-edge endpoints (see §3.4).
- Only the rectangular shapes (`rect`, `rounded_rect`) are designed to host item rows; on other shapes the rows are drawn but may not align with the outline.

### 2.4 Background and Corner Radius

A `block()` may carry a `background:` colour (CSS hex) and a `corner_radius:` (grid units). The background fill is drawn behind the block outline, and the corner radius rounds the rectangle's corners:

```aelm
ANALOG: block(shape: rect, label: "Analog", background: "#cfe2f3", corner_radius: 1) {
    items {
        "ADC 12-bit"
        "DAC"
    }
}
```

- `background:` accepts a 3- or 6-digit hex string (`"#cfe"` or `"#cfe2f3"`). The leading `#` is required.
- `corner_radius:` is a grid-unit value applied to all four corners.
- The title is drawn inside the top of the block body (not above it), so the background fill spans the whole block including the title band.

### 2.5 Convenience-Display Nesting (`display { }`)

A `block()` body may declare a `display { }` block containing nested `block()` children. These children are drawn **inside** the parent block at their `place:` offset — but they carry **no electrical meaning**: no connection lines are drawn between a display child and anything else, and the children do not participate in nets or DRC.

```aelm
ANALOG: block(shape: rect, label: "Analog", background: "#cfe2f3") {
    display {
        ADC1: block(shape: rect, label: "ADC") place: (2, 3)
        DAC1: block(shape: rect, label: "DAC") place: (9, 3)
    }
} place: (16, 0)
```

- A display child's `place:` offset is **parent-origin-relative** — the offset is measured from the top-left of the parent block body, not from the diagram origin.
- The parent block **auto-scales** to contain all display children (see §1 auto-scale). Children placed at negative offsets push the parent's bounds outward and raise `W_BD_103`.
- Display nesting is **visual only**. To express a real electrical relationship between a parent and its sub-components, give the parent a *type reference* (`FOO: SubModule(...)`) and define the connections in the drilled-down child diagram — never via `display { }`. Wiring a display child's port raises `E_BD_005`.
- Nesting may recurse to any depth (`display { }` children may themselves have `display { }`).

### 2.6 Making a Block a Backdrop (`interactive: false`)

In the editor, a parent block sits *on top of* its display children, so a click on the parent body lands on the parent rather than the child inside it. Add `interactive: false` to the parent so it becomes a **click-through backdrop**: it still draws normally, but it is removed from canvas hit testing, and clicks pass through to the display children inside it.

```aelm
ANALOG: block(shape: rect, label: "Analog", background: "#cfe2f3") {
    display {
        ADC1: block(shape: rect, label: "ADC") place: (2, 3)
        DAC1: block(shape: rect, label: "DAC") place: (9, 3)
    }
} place: (16, 0) interactive: false
```

- `interactive:` defaults to `true`; omit it for a normally-selectable block. Only `interactive: false` has an effect.
- The hint goes in the instance-hint slot, **after** the `{ ... }` body (alongside `place:` / `lock:`).
- In the WebView you can toggle it from the block's right-click menu (**Toggle Interactive**) — the same gesture figures already use.
- This is the same opt-out figures use; a non-interactive block, like a non-interactive figure, can only be re-enabled by editing the source (it has no hit target to right-click once it is click-through).
- Display children remain fully interactive regardless of the parent's setting — they can also be selected and dragged directly even when the parent is interactive, since nested elements take hit-test priority.

### 2.7 Exposed Connectors (`connectors { }`)

A `block()` body may declare a `connectors { }` block holding one or more `connector(...)` primitives. A connector represents a **physical connector** that crosses a block boundary (a board-to-board harness, an external plug). Instead of listing every signal pin on the block edge, the connector is drawn as one small simplified mark (a half-circle "edge connector" glyph) with its `tag`/`label`, so the diagram stays readable.

```aelm
BOARD: block(shape: rect, label: "Main Board") {
    items {
        "STM32 MCU"
    }
    connectors {
        J1: connector(tag: "J1", label: "UART") {
            signals {
                tx:  out
                rx:  in
                gnd: inout
            }
            expose { edge: right  pos: 5 }
        }
        J2: connector(tag: "J2", label: "PWR") {
            signals { vin: in  gnd: inout }
            expose { edge: left  pos: 8 }
        }
    }
} place: (4, 4)
```

**`connector(...)` arguments**

- `tag:` — required string. The physical connector's unique identifier (e.g. `"J1"`). Tags must be unique across the whole project (see [§2.8](#28-connector-mates-and-propagation) for the mate/propagation rules).
- `label:` — optional string. The text drawn beside the glyph; defaults to the `tag` when omitted.

**`connector` body**

- `signals { name: direction  [pin: <n>] }` — required, at least one signal. `direction` is `in` / `out` / `inout`. The optional `pin: <number>` records the physical pin assignment on the connector housing; it is used by DRC to verify that mated connectors agree on which signal goes to which pin. The signal set is carried in the IR for later signal-name matching; the individual signals are **not** drawn on the boundary — only the connector's `label` (or `tag`) appears at the upper layer. Per-signal text belongs in the drill-down view (BD-Connector §8).
- `expose { edge: <e>  pos: <n> }` — optional. Declares where on the parent block's boundary the simplified glyph appears.
  - `edge:` is one of `left` / `right` / `top` / `bottom`.
  - `pos:` is the position **along that edge**, measured in grid units from the block origin (its top-left corner), one axis only: `left`/`right` use `pos` as the vertical offset, `top`/`bottom` as the horizontal offset.
  - When `expose` is omitted the connector is local to the diagram and draws nothing on the boundary.

**Rendering & sizing**

- The half-circle bump points **outward** from the edge; the `tag`/`label` reads **inside** the block.
- The parent block **auto-scales** so every exposed connector's `pos` fits within the edge, plus a small margin for the glyph and label. A label-only block that owns a connector is sized for the connector even if it has no items / display children.

**Diagnostics**

- `E_CN_001` — `connector(...)` is missing its `tag:` or its `signals { }` block is empty.
- `E_CN_005` — `expose { edge: ... }` names an edge outside `left` / `right` / `top` / `bottom` (the bad `expose` is dropped so the renderer never sees an invalid edge).
- `W_CN_105` — a connector signal has no `pin:` number assigned; the connector can still be drawn and mated, but DRC cannot validate pin agreement.
- `E_CN_007` — two signals within the same connector declare the same `pin:` number.
- `E_CN_008` — two mated connectors agree on signal names but disagree on which physical pin each signal lands on. The diagnostic spans the conflicting `<=>` statement.

### 2.8 Connector Mates and Propagation (`connectors { J1 <=> J2 }`)

A module may declare a module-level `connectors { }` block that **mates** two exposed connectors with the `<=>` operator. A mate represents the physical link (a harness / cable) between two connectors and is drawn as one thick line joining their boundary glyphs.

```aelm
module Unit {
    stereotype: electrical_block
    instances {
        BOARD_A: BoardA place: (0, 0)    // contains J1 (expose: right)
        BOARD_B: BoardB place: (40, 0)   // contains J2 (expose: left)
    }
    connectors {
        J1 <=> J2        // physical harness between J1 and J2
    }
}
```

The module-level `connectors { }` block may hold both `<=>` mate statements and inline `connector(...)` definitions.

**Propagation model.** Exposed connectors **propagate upward** through the hierarchy: a connector exposed in a child module appears on that child's block boundary at every layer above it — **until it is mated**. Mating a connector with `<=>` *terminates* its propagation: a mated connector does not rise to the next layer. This mirrors physical reality — once a connector is plugged into its counterpart, it is an internal wire and is no longer exposed externally.

Propagation only follows **type-reference drill-down** (an instance whose type is another module). Convenience-display nesting (`display { }`) never participates, because display children carry no real connections.

**Rules**

- A connector tag is **unique across the entire hierarchy** — defining the same tag twice (even in different nested modules) is an error.
- One connector mates **at most once** — `J1 <=> J2` then `J1 <=> J3` is an error.
- `<=>` may only reference tags that are exposed at the current layer.
- The signal sets of the two mated connectors are checked for name and direction compatibility (signals are not drawn, but the integrity is verified).

**Diagnostics**

- `E_CN_002` — duplicate connector tag across the hierarchy.
- `E_CN_003` — connector already mated (one connector = one mate).
- `E_CN_004` — `<=>` references a tag that is not defined or not exposed at this layer.
- `W_CN_101` — the two mated connectors' signal-name sets differ (the diff is reported).
- `W_CN_102` — a shared signal name has conflicting directions (e.g. `out` ↔ `out`).

### 2.9 Drill-down and Visual Differentiation

Block diagrams strictly separate "display-only nesting" from "references with an implementation." The drawing makes the kind of each block obvious at a glance.

| State | DSL | Rendering | Drill-down |
|------|-----|------|------|
| **Implementation reference (resolved)** | `AMP1: Amplifier` (type is a module) | Solid border + `≡` icon at bottom-right | Yes (`F12` / `Ctrl+Click` opens the child diagram) |
| **Concept block (leaf)** | `block(shape:, label:)` (no type reference) | Solid border, label only | No |
| **Convenience-display nesting** | `block() { display { ... } }` | Children drawn inside; no real connection lines | No (already shown expanded) |
| **Unresolved reference** | `FOO: Missing` (type undefined) | Dashed border + `!` warning icon | No |

- An **implementation reference** (with `≡`) carries real electrical connections; its interior is defined in the lower-layer `.aelm` you drill into. The `≡` icon signals "you can descend into this."
- **Convenience-display nesting** (`display { }`) is purely a visual overview and does not participate in electrical nets. Real connections are always written in the drill-down target (see [§6 Convenience-display nesting vs real connection](#)).
- The hierarchy **depth limit has been removed** — arbitrary drill-down depth is allowed. Only circular references are caught, via `E_HIR_001`.

For the full drill-down UX (go-to-def, status-bar notifications, outline view) see [Editor LSP §4](en-Editor-LSP#4-go-to-definition).

### 2.10 Block Frame Style Cascade (`border-style`, `stroke_width`)

A block's frame line width and line style are set in the module's `style { }` block and resolve **per key** through four layers, highest priority first:

1. **individual** — the `#NAME { ... }` rule of the block itself
2. **group** — the `#NAME { ... }` rule of a block that *contains* it (via `instances { }` or `display { }`); with nested containers the innermost group wins
3. **global** — the universal `* { ... }` rule
4. **default** — the historical frame (`0.25` mm, solid)

| Key            | Values                                          |
|----------------|-------------------------------------------------|
| `stroke_width` | a number greater than `0` (mm), e.g. `0.5mm`    |
| `border-style` | `solid` or `dashed`                             |

```aelm
style {
    * { stroke_width: 0.4mm; }
    #POWER_DOMAIN { border-style: dashed; }   // group: dashed frame, inherited by its blocks
    #LDO { stroke_width: 1mm; }               // individual: keeps the group's dashed line
}
```

Only the innermost 8 enclosing groups are consulted. An invalid value reports `E_BST_002` at the offending declaration and the next layer applies; an unknown hyphenated key reports `E_BST_001`; a block nested in more than 8 groups reports `W_BST_003` once per chain. Frame styles never change connectivity or DRC results.

### 2.11 Monochrome Default and `.astyle` Colors

A module declared `stereotype: block_diagram` (`electrical_block` is the same stereotype) is drawn in **grey scale**: frames, connections, arrows, text and block bodies are black on white (light-grey ink on a dark-grey canvas with `--theme dark`), and every colour has R = G = B. The colour theme `default.astyle` (green wires and so on) does not apply to it. Other stereotypes — and a module that merely contains blocks without declaring `stereotype: block_diagram` — are drawn as before.

Add colour in a `.astyle` next to the `.aelm` (same file stem, or the CLI's `--style <file>`; MCP `render_svg` / `render_png` take `astyle_source`). Only what the stylesheet names leaves the grey scale:

```astyle
#POWER { fill_color: #ffe0b2; stroke_color: #e65100; }   // one block, instance or group
wire   { color: #cc0000; }                                // every connection and arrowhead
```

| Rule                               | Colours                                                          |
|------------------------------------|------------------------------------------------------------------|
| `#NAME { fill_color: #rrggbb; }`   | the body of block `NAME` (not the blocks nested inside it)       |
| `#NAME { stroke_color: #rrggbb; }` | the frame of block `NAME` (not the blocks nested inside it)      |
| `wire { color: #rrggbb; }`         | every connection line and arrowhead                              |
| `background { color: #rrggbb; }`   | the canvas                                                       |

`NAME` is a block, instance or group of the diagram at any nesting depth. A colour is `#RRGGBB` or `#RRGGBBAA`. Stylesheet mistakes are always reported with the stylesheet's file name and line, and the diagram is still drawn:

| Code        | Severity | Trigger                                                                                                   |
|-------------|----------|-----------------------------------------------------------------------------------------------------------|
| `E050`      | Error    | The stylesheet has a syntax error. The whole stylesheet is discarded and the diagram is drawn in grey scale. |
| `E051`      | Error    | A colour value is not `#RRGGBB` / `#RRGGBBAA` (`red`, `#12345`). That declaration is skipped; the valid ones apply. |
| `E_MON_001` | Error    | A `#NAME` selector names no block, instance or group of the `block_diagram`. That rule is skipped; the valid ones apply. |

`aelm render` prints these on stderr and exits 0; `aelm pipeline` puts them in the JSON `diagnostics`, sets `success: false` and exits 1; the WASM `get_group_diagnostics_with_style` export, the LSP and the MCP render tools report the same codes.

The grey-scale palette:

| Element                                | Light                             | Dark                              |
|----------------------------------------|-----------------------------------|-----------------------------------|
| Frames, connections, arrows, pin stubs | `#000000`                         | `#d8d8d8`                         |
| Text                                   | `#000000`                         | `#e6e6e6`                         |
| Block body                             | `#ffffff`                         | `#ffffff`                         |
| Canvas / grid / sub-grid               | `#ffffff` / `#dcdcdc` / `#f0f0f0` | `#1e1e1e` / `#444444` / `#333333` |

### 2.12 Drill-down SVG Export (`aelm export-drilldown`)

A hierarchical block diagram — blocks that are module references (`ALPHA_INST: Alpha`, or `UART: board.UartLogic` across files) — can be exported as one SVG per module level:

```bash
aelm export-drilldown system.aelm --out-dir out/
```

- The root module is level 1 and is written to `out/<Root>.svg`; every module reached through module references is written to `out/<Module>.svg`. A module referenced from several blocks is one level and one file.
- Each module-reference block in a parent SVG is wrapped in `<a id="blk-<BLOCK>" href="<Child>.svg">`. The `href` is a bare file name, so the directory can be moved or served as is. Other blocks, and references that could not be followed, get no link.
- The depth limit is the fixed constant 16 (the root is depth 1). An unresolved reference (`E_DDN_001`), a cycle (`E_DDN_002`, with the `A -> B -> A` path) and a reference deeper than 16 (`E_DDN_003`) are each reported once as a warning with its `line:column`; the remaining levels are still exported.
- Output is deterministic: the same input gives the same file names and bytes. `--json` returns the file list, the parent/child hierarchy and the diagnostics; the MCP tool `export_drilldown` returns the same result with each level's SVG attached.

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

Pin-dotted endpoints (`A.pin -> B`) on a non-block instance are **not** allowed inside `flow { }` — diagnostic `E_BD_002` will fire (see §6).

### 3.4 Sub-item Endpoints (`Block.Item`)

A flow edge can target an individual item inside a block using dotted notation. The endpoint resolves to the matching row declared in that block's `items { }`, and the arrow anchors at the item's vertical position on the block's left or right edge:

```aelm
flow {
    IR.ModuleDef     -> EST.NetlistBuilder
    IR.ConnectionDef -> EST.NetlistBuilder
    IR.PinDef        -> EST.Stamper
}
```

- `Block.Item` is valid only when `Block` is a `block()` instance **and** `Item` is one of its declared `items`. Referencing an item the block does not declare raises `E_BD_007` (see §6).
- A dotted reference whose left side is *not* a block (e.g. a part instance pin, `R1.p1`) is treated as an electrical pin and still raises `E_BD_002`.
- Bare endpoints (`IR -> EST`) continue to anchor at the block edge / center as before; mixing bare and sub-item endpoints in one diagram is fine.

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

## 6. Diagnostics (`E_BD_001` – `E_BD_007`, `E_BST_*`)

| Code       | Severity | Trigger                                                                                                               |
|------------|----------|-----------------------------------------------------------------------------------------------------------------------|
| `E_BD_001` | Error    | `stereotype:` value is not one of `circuit` / `block_diagram` / `flow_chart`.                                         |
| `E_BD_002` | Error    | A pin-dotted endpoint (`A.pin -> B`) on a non-block instance appears inside a `flow { }` block. Flow edges must be instance-to-instance (or `Block.Item`). |
| `E_BD_003` | Error    | `block()` / `flow_node()` omits the required `shape:` argument, or the argument value is empty.                       |
| `E_BD_004` | Error    | `shape:` names an unknown template, or mixes the two vocabularies (block shape on `flow_node()`, flow shape on `block()`). |
| `E_BD_007` | Error    | A sub-item endpoint (`Block.Item`) names an item that is not declared in that block's `items { }` list.               |
| `E_BST_001` | Error   | A hyphenated style key other than `border-style` (e.g. `border-colour`).                                              |
| `E_BST_002` | Error   | `border-style` is not `solid`/`dashed`, or `stroke_width` is not a number greater than `0`. Reported at the declaration. |
| `W_BST_003` | Warning | A block is nested in more than 8 groups; the outer groups are ignored for its frame style.                            |

These diagnostics are raised during IR construction and surface in the Problems panel / CLI `aelm check`. Fix the DSL at the source; the renderer skips any instance that still has an `E_BD_*` error.

## 7. Current Limitations

- Block-to-block connections that are **not** via bundle ports (i.e. pin-less `block() -> block()` wiring) are drawn by the flow lane only — if you need electrical semantics, declare real pins via a `ports { }` body on the block stub and wire with `==`.
- `stereotype:` affects defaults only; it does not force a lane. A block-diagram module may still contain `connections { }` and a flow-chart module may still contain `instances` of real parts.

## 8. See Also

- [Port Bundles](en-DSL-Port-Bundle) — `bundle { }`, `==`, multi-drop
- [Symbol Templates](en-Stdlib-Symbols) — the 19 block + 10 flow built-in symbols
- [Breadcrumb Navigation](en-Editor-Breadcrumb) — drill-down UX for hierarchical block diagrams
- [Circuit Patterns](en-Circuit-Patterns) — end-to-end examples
- [Module Definition](en-DSL-Module-Definition) — full module syntax
