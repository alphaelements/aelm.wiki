> [!NOTE]
> [日本語版はこちら](../ja/Editor-Overview)

# Editor Overview

## 1. Overview

Aelm provides a **Custom Editor** in VSCode for `.aelm` files. When you open an `.aelm` file, it renders your circuit schematic from DSL code in real-time. The editor combines the convenience of a text editor with the visual feedback of a graphical schematic tool.

## 2. View Modes

Three view modes are available, switchable via commands or toolbar icons:

| Mode | Command | Description |
|------|---------|-------------|
| **Diagram Only** | `aelm.showDiagramOnly` | Full-screen schematic view. The entire editor area is dedicated to the rendered diagram. |
| **Code Only** | `aelm.showCodeOnly` | Standard text editor. No diagram panel is shown. |
| **Side by Side** | `aelm.showSideBySide` | Code on the left, diagram on the right. This is the **default** mode. |

You can switch modes at any time without losing your work. The diagram updates instantly when you return to a mode that includes it.

## 3. How It Works

The rendering pipeline transforms your source code into a visual schematic:

```
Source Text → Parse → IR → Layout → Route → Render → Canvas
```

- **Forward sync** -- When you edit the source text, the diagram updates automatically. Every keystroke triggers a re-parse and re-render cycle.
- **Reverse sync** -- When you interact with the diagram (moving a component, drawing a wire), the corresponding source code is updated to reflect the change.

This bidirectional synchronization keeps the code and the diagram in perfect agreement at all times.

## 4. File Associations

Aelm registers the following file associations:

| Extension | Behavior |
|-----------|----------|
| `.aelm` | Opens in the Custom Editor by default. Syntax highlighting and language features are active. |
| `.alib` | Syntax highlighting and language features are active. Opens in the standard text editor. |
| `.astyle` | Syntax highlighting via the `astyle` language ID. |

## 5. Language Support

Two language IDs are registered with VSCode:

- **`aelm`** -- Used for `.aelm` and `.alib` files. Provides full language support including diagnostics, completion, and hover information.
- **`astyle`** -- Used for `.astyle` files. Provides syntax highlighting for style/theme definitions.

## 6. Syntax Highlighting

TextMate grammars provide keyword coloring for both language IDs:

- **aelm grammar** -- Highlights keywords (`part`, `module`, `net`, `place`, `rot`, etc.), identifiers, numeric values, comments, and string literals.
- **astyle grammar** -- Highlights style-specific keywords, property names, color values, and units.

## 7. Snippets

Code snippets are available for common patterns. Type the prefix and press `Tab` to expand:

| Prefix | Description |
|--------|-------------|
| `part` | Part definition template |
| `module` | Module definition template |

Snippets insert a complete skeleton with placeholders, so you can tab through and fill in the details.

## 8. Export

Export your schematic as SVG via the command `aelm.exportSvg`. A button is also available in the editor title bar for quick access.

The exported SVG preserves the full rendering -- components, wires, labels, and styling -- and can be used in documentation, presentations, or further processed with vector graphics tools.

---

See also:

- [Editor Viewport](Editor-Viewport) -- Pan, zoom, and grid controls
- [Getting Started](Getting-Started) -- First steps with Aelm
- [DSL Overview](DSL-Overview) -- The Aelm circuit description language
