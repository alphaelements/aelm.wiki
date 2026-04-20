> :book: [日本語版はこちら](ja-Editor-Breadcrumb)

# Breadcrumb Navigation and Drill-Down

Block diagrams in Aelm are hierarchical: a `block()` in one module can be realised by another `module` further down, and users routinely need to walk up and down the hierarchy to inspect a subsystem. The Aelm VSCode extension provides a **breadcrumb bar** plus **drill-down** actions so you never lose your place.

This page covers:

- What the breadcrumb bar shows
- The three ways to drill down (F12, Ctrl/Cmd+Click, right-click)
- How drill-down behaves on `block()` stubs, `flow_node()` nodes, and bundle ports
- Cursor feedback and status-bar messages
- Jumping back up the hierarchy

Prerequisites: this assumes you have at least one `.aelm` file open in the Aelm Custom Editor. See [Editor Overview](en-Editor-Overview) for the general layout.

## 1. The Breadcrumb Bar

The breadcrumb bar sits along the top edge of the diagram pane. Each segment represents one level of the currently-focused hierarchy, left-to-right from the file root down to the currently-opened module / block.

```
[file.aelm]  >  [TopBoard]  >  [SensorHub]  >  [MCU]
```

- Each segment is a button. Clicking it immediately jumps the viewport to that level.
- The last segment is rendered as the active crumb and is not clickable.
- When the file changes on disk the bar refreshes automatically — stale crumbs are pruned.

## 2. Drill-Down Actions

Three input methods trigger a drill-down:

| Action                          | Input                                                             | Target                                  |
|---------------------------------|-------------------------------------------------------------------|-----------------------------------------|
| Go to Definition                | `F12` with the cursor on an instance, port, or bundle identifier  | Definition source (module / bundle)     |
| Ctrl/Cmd+Click                  | `Ctrl` (Windows / Linux) or `Cmd` (macOS) + click on an instance  | Same as F12                             |
| Drill-down via context menu     | Right-click on an instance → **Drill Down**                       | Child module, or stub notification      |

All three resolve to the same underlying LSP request, so whichever is most convenient at the moment works.

### 2.1 Drilling into a `block()` Instance

Pointing at a `block()` instance and pressing F12:

- **With an implementation** — if a top-level `module` with the same name exists in the current file or in imported `.alib` files, the editor pushes a new crumb and renders that module.
- **Without an implementation** — if the block is a bare stub (see [Block & Flow Diagrams §5](en-DSL-Block-Diagram#5-implementation-less-blocks-interface-stubs)), the status bar briefly reports `no implementation yet: MCU` and the cursor style flips back to the default arrow. Your viewport does **not** jump.

This is deliberate. It lets you sketch a system top-down, leave stubs for unimplemented parts, and keep F12 non-destructive until an implementation exists.

### 2.2 Drilling into a `flow_node()` Instance

`flow_node()` nodes do not currently have implementations to drill into. F12 / Ctrl+Click on a flow node surface instead reveal **edge references** — the status bar reports how many `flow { ... }` edges touch the node and highlights them in the diagram.

### 2.3 F12 on a Bundle Port

F12 on a bundle port identifier jumps to the top-level `bundle { }` declaration of that type. This works whether the cursor is on:

- The type in a `ports { }` block (`i2c_host: I2C out`), or
- A bundle endpoint inside `connections { }` (`MCU.i2c_out == SENSOR.i2c_in`), or
- A `.signal` access (`MCU.i2c_out.scl -> ...`).

For `.signal` access the LSP additionally surfaces references to that specific signal, so you can find every `.scl` pick across the file.

## 3. Cursor and Status-Bar Feedback

The editor uses two visual cues to tell you whether an identifier under the mouse is drillable:

- **Drillable** (`block()` with a matching module, bundle port, regular part) — cursor switches to the "link" (pointer) style on hover.
- **Stub / leaf** (`block()` with no implementation, pin-less `flow_node()`) — cursor stays as the default arrow. Ctrl/Cmd-click still triggers an F12 attempt, which will then surface the appropriate status-bar message.

Status-bar messages during drill-down:

| Message                              | Meaning                                                              |
|--------------------------------------|----------------------------------------------------------------------|
| `Drilling down: MCU → SensorCore`    | Success. The new module is being loaded into the viewport.           |
| `no implementation yet: MCU`         | `block()` stub without a matching `module` — F12 is a no-op.         |
| `3 references in flow { ... }`       | F12 on a `flow_node()` — the three flow edges touching it are lit.   |
| `Bundle I2C — 2 signals`             | F12 on a bundle port or `.signal` access.                            |

The message is transient (a few seconds) and is also available in the VSCode Output panel (`Aelm Language Server`) when you need a record.

## 4. Walking Back Up

Two ways to return to a parent level:

- Click any earlier segment on the breadcrumb bar.
- Use the editor's back command — `Alt+Left` / `Ctrl+-` (same binding as VSCode's global "Go Back"), provided the Aelm Custom Editor is focused.

The breadcrumb always reflects the truth of what you are looking at, so you can trust it as the canonical "where am I" indicator even after several drill-downs.

## 5. Limitations

- The breadcrumb tracks structure only — it does not preserve pan / zoom state between levels. When you return via the breadcrumb the viewport is reset to fit the new level.
- Drill-down resolves names inside the current workspace: imported `.alib` modules work, but cross-project references (git submodules, URL imports) are not yet followed.

## 6. See Also

- [Block & Flow Diagrams](en-DSL-Block-Diagram) — `block()` / `flow_node()` syntax and interface stubs
- [Port Bundles](en-DSL-Port-Bundle) — bundle definitions and `==`
- [LSP Features](en-Editor-LSP) — the language-server capabilities that drive drill-down
- [Editor Commands](en-Editor-Commands) — keybindings reference
