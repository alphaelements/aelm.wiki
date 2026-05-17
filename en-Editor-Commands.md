> [!NOTE]
> [日本語版はこちら](ja-Editor-Commands)

# Editor Commands

## 1. Overview

AELM registers a set of VSCode commands and keyboard shortcuts that operate within the Custom Editor. These commands control view modes, canvas interactions, undo/redo, and export. All commands are scoped so they only activate when an `.aelm` file is open in the Custom Editor.

## 2. Commands

The following commands are registered by the AELM extension. Each command ID can be invoked via the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`).

| Command ID | Title | Keybinding | Context |
|------------|-------|------------|---------|
| `aelm.undo` | Undo | Ctrl+Z (Cmd+Z on Mac) | Custom editor active |
| `aelm.redo` | Redo | Ctrl+Shift+Z / Ctrl+Y (Cmd+Shift+Z / Cmd+Y on Mac) | Custom editor active |
| `aelm.toggleGrid` | Toggle Grid Display | -- | Custom editor active |
| `aelm.zoomToFit` | Zoom to Fit | Ctrl+0 (Cmd+0 on Mac) | Custom editor active |
| `aelm.resetZoom` | Reset Zoom | Ctrl+Shift+0 (Cmd+Shift+0 on Mac) | Custom editor active |
| `aelm.showDiagramOnly` | Show Diagram Only | -- | Code-only mode |
| `aelm.showCodeOnly` | Show Code Only | -- | Custom editor mode |
| `aelm.showSideBySide` | Show Side by Side | -- | Any mode |
| `aelm.exportSvg` | Export as SVG | -- | Custom editor active |
| `aelm.exportPng` | Export as PNG | -- | Custom editor active |

## 3. Keyboard Shortcuts

Global keybindings are active whenever the AELM Custom Editor has focus. These are registered at the VSCode level and override the default text editor bindings within the custom editor context.

| Shortcut | macOS | Action | Context |
|----------|-------|--------|---------|
| Ctrl+Z | Cmd+Z | Undo | `activeCustomEditorId == aelm.circuitEditor` |
| Ctrl+Shift+Z | Cmd+Shift+Z | Redo | `activeCustomEditorId == aelm.circuitEditor` |
| Ctrl+Y | Cmd+Y | Redo (alt) | `activeCustomEditorId == aelm.circuitEditor` |

These keybindings use the `when` clause `activeCustomEditorId == 'aelm.circuitEditor'` so they do not interfere with other editors.

## 4. Canvas Keyboard Shortcuts

The following shortcuts are handled inside the schematic WebView canvas. They apply when the canvas has focus and a component or wire is selected.

| Key | Action |
|-----|--------|
| R | Rotate selected component +90 degrees |
| X | Mirror horizontal |
| Y | Mirror vertical |
| L | Toggle lock level |
| Delete | Delete selected wire |

These keys are intercepted by the WebView and do not propagate to VSCode. They are only active when the diagram canvas has keyboard focus.

## 5. Undo/Redo System

AELM uses a **unified undo manager** that coordinates across `.aelm` and `.astyle` files:

- **Single timeline** -- Diagram moves (`.astyle`) and code edits (`.aelm`) share one undo stack. There is no separate undo history for each file.
- **Ctrl+Z always undoes the most recent operation** regardless of which file it modified. If you move a component in the diagram (which writes to `.astyle`) and then edit code (which writes to `.aelm`), pressing Ctrl+Z undoes the code edit first, and pressing it again undoes the component move.
- **Prevents conflicting undo states** when switching between code and diagram views. Because both files share a single timeline, the undo/redo position is always consistent.
- **Redo follows the same principle** -- Ctrl+Shift+Z (or Ctrl+Y) re-applies the next operation in the timeline, regardless of file.

## 6. Export Operations

### SVG Export

Invoke `aelm.exportSvg` from the Command Palette or the editor title bar icon. A save dialog appears with the default file name derived from the active `.aelm` document (e.g. `amplifier.svg`), and the current document is rendered to an SVG file via the WASM engine. The exported SVG preserves all components, wires, labels, and styling. SVG dimensions use 15 px/mm (matching the editor's default zoom) and are capped at A2 landscape size (8910 px on the longer axis) by default. The `max_pixels` export option can override this limit.

Requirements:
- The WASM engine must be loaded (the extension activates it automatically when opening `.aelm` files).
- The document must parse without errors.

### PNG Export

Invoke `aelm.exportPng` from the Command Palette or the editor title bar icon. The command generates an SVG via the WASM engine, then rasterizes it through the WebView Canvas at 2× resolution. A save dialog appears with the default file name derived from the active document (e.g. `amplifier.png`).

Requirements:
- The WASM engine must be loaded.
- The document must parse without errors.
- A WebView panel for the document must be open (the Canvas API is used for rasterization).

## 7. Editor Title Bar Icons

The AELM Custom Editor adds icons to the editor tab's title bar for quick access to common operations:

- **View mode toggle icons** -- Switch between diagram-only, code-only, and side-by-side views without using the Command Palette.
- **Export SVG button** -- One-click export of the current schematic.
- **Export PNG button** -- One-click rasterized export at 2× resolution.

These icons are grouped in the navigation area of the editor tab and are only visible when an `.aelm` file is open in the Custom Editor.

---

## See Also

- [Editor Overview](Editor-Overview) -- View modes, file associations, and rendering pipeline
- [Editor Viewport](Editor-Viewport) -- Pan, zoom, and grid controls
- [Getting Started](Getting-Started) -- First steps with AELM
- [Style Reference](Style-Reference) -- Customize colors, fonts, and line widths
