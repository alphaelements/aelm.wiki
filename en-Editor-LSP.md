> [!NOTE]
> [日本語版はこちら](ja-Editor-LSP)

# Language Server Protocol Features

## 1. Overview

AELM includes a built-in Language Server based on [tower-lsp](https://github.com/ebkalderon/tower-lsp), providing IDE features for `.aelm` and `.alib` files. The language server runs as a subprocess of the VSCode extension and communicates over the Language Server Protocol (LSP), delivering real-time feedback as you write circuit descriptions.

## 2. Auto-Completion

Auto-completion is triggered by typing `:` or `.`, or by pressing `Ctrl+Space` manually. Suggestions are **position-aware** -- the completion list filters based on the cursor's context within the document structure.

### Keywords

Top-level and block-level keywords are suggested where syntactically valid:

`part`, `module`, `pins`, `instances`, `connections`, `nets`, `symbol`, `params`, `footprints`, `metadata`, `use`, `ports`

### Pin Electrical Types

Inside a `pins` block, the following electrical types are offered:

| Type | Description |
|------|-------------|
| `passive` | General-purpose pin (resistors, capacitors, etc.) |
| `input` | Signal input pin |
| `output` | Signal output pin |
| `power` | Power supply pin (VCC, VDD) |
| `ground` | Ground reference pin |
| `bidirectional` | Pin that can drive or receive signals |
| `open_collector` | Open-collector/open-drain output |
| `no_connect` | Pin intentionally left unconnected |

### Built-in Symbol Templates

Inside a `symbol` block, built-in templates are suggested:

`resistor`, `capacitor`, `transistor_npn`, `op_amp`, `ic`, `connector`, and others from the standard symbol library.

### Part and Module Names

Inside an `instances` block, all user-defined **part names** and **module names** from the current document are offered as instance type completions.

### `nc:` Pin-Name Completion

When the cursor is inside an `nc: [...]` bracket list, the LSP offers pin names sourced from the instance's part definition:

```
instances {
    U1: MCU nc: [<cursor here>]   // → gpio0, gpio1, gpio2, … offered
}
```

Typing `nc: ` (with a trailing space, before `[`) additionally offers the `all` keyword as a snippet. Pin names are resolved dynamically from the current document and any imported `.alib` files.

## 3. Hover Information

Hover over any identifier to see contextual information in a tooltip:

| Target | Information Shown |
|--------|-------------------|
| **Part name** | Full part definition summary -- pins, parameters, symbol, and footprints |
| **Module name** | Module definition with ports and internal structure overview |
| **Instance name** | Instance type, bound parameters, and complete pin list |
| **Pin type keyword** | Description of the electrical type and its DRC implications |
| **`///` documented item** | The doc comment text rendered as Markdown |

Hover tooltips use Markdown formatting and include code snippets where appropriate.

## 4. Go to Definition

Press `F12` or `Ctrl+Click` on an identifier to jump to its definition:

| Target | Navigation |
|--------|------------|
| **Part name** | Jumps to the `part` definition block |
| **Module name** | Jumps to the `module` definition block |
| **Net name** | Jumps to the `net` declaration |
| **`use` path** | Navigates to the resolved `.aelm` or `.alib` file. Works for both the segment form (`use passive::{Resistor}`) and the string-literal form (`use "stdlib/parts/passive.alib"`) — the latter path is as clickable as the former (#148). |

Go to Definition works **across files** for imported parts. When a part is brought in via a `use` statement, `F12` opens the source file and positions the cursor at the part definition.

### Block-diagram drill-down

In the block-diagram layer, `F12` / `Ctrl+Click` drills down from a **type-referencing block** (a module reference of the form `FOO: SubModule`) into its implementation (the lower-layer `.aelm`).

| Cursor target | Behaviour |
|------|----------------|
| **Resolved module reference** (`AMP1: Amplifier`) | Jumps to the child module definition. The block renders a `≡` icon at its bottom-right |
| **`block()` primitive** (concept block, no type reference) | No drill-down target. Notifies via the status bar |
| **`flow_node()` primitive** | No drill-down target. Notifies via the status bar |
| **Convenience-display nested** `display {}` child | Not drillable (already shown expanded inline) |
| **Unresolved reference** | Renders with a dashed border and a `!` warning icon |

The hierarchy depth limit has been removed — arbitrary drill-down depth is allowed (only circular references are caught, via `E_HIR_001`).

### `.aproj` anchoring (#147)

The LSP anchors every lookup — stdlib, external libraries, `use` resolution — to the `.aproj` **in the same directory as the source file**. Ancestor directories are no longer walked. If a file contains `use` statements without an adjacent `.aproj`, the server publishes `E_PROJ_001` as a diagnostic right on the first `use` line. Builtin-only circuits keep working without a `.aproj`.

## 5. Document Symbols

Press `Ctrl+Shift+O` or use the **Outline** panel in the sidebar to see the document structure at a glance.

| DSL Element | Symbol Kind | Display |
|-------------|-------------|---------|
| `part` | `Struct` | Top-level entry |
| `module` | `Module` | Top-level entry |
| Instance | `Field` | Child of its containing module |
| `block()` primitive | `Field` | Child of its containing module |
| `flow_node()` primitive | `Field` | Child of its containing module |
| Net | `Variable` | Child of its containing module |

The symbol list supports fuzzy search -- type a name in the Outline panel to filter.

## 6. Diagnostics

The language server publishes diagnostics in real-time, producing inline squiggly underlines with error or warning messages.

### Diagnostic Categories

| Category | Examples |
|----------|----------|
| **Parse errors** | Syntax problems -- missing braces, unexpected tokens, malformed expressions |
| **IR build errors** | Semantic issues -- undefined part types, duplicate names, invalid parameter values |
| **Import resolution errors** | Circular imports, unresolved `use` paths, missing files |
| **DRC warnings and errors** | Unconnected pins, power-ground shorts, floating nets |

### Trigger Events

Diagnostics are published on:

- **File open** -- Full analysis runs when a file is first opened
- **Text change** -- Incremental re-analysis on each edit
- **File save** -- Full re-analysis including cross-file checks

Error messages include the source location (line and column), a human-readable description, and where applicable, suggestions for fixing the issue.

---

See also:

- [Editor Overview](Editor-Overview) -- General editor features and view modes
- [Editor Commands](Editor-Commands) -- Available commands and keybindings
- [DSL Overview](DSL-Overview) -- The AELM circuit description language
- [Editor Markdown Preview](Editor-Markdown-Preview) -- Rendering circuits in Markdown files
