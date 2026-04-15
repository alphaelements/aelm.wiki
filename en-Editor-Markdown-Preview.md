> [!NOTE]
> [日本語版はこちら](../ja/Editor-Markdown-Preview)

# Markdown Preview Integration

## 1. Overview

Aelm provides a **markdown-it plugin** that renders circuit diagrams directly inside VSCode's built-in Markdown preview. This lets you embed live circuit schematics in any Markdown file -- design notes, README files, or technical specifications -- without leaving the editor.

## 2. Usage

Use fenced code blocks with the `aelm` language identifier:

````markdown
```aelm
module Example {
    instances {
        R1: Resistor(value: 10k)
        R2: Resistor(value: 4.7k)
    }
    connections {
        R1.p2 -> R2.p1
    }
}
```
````

When you open the Markdown preview (`Ctrl+Shift+V` or the preview button), the code block above renders as an **SVG circuit diagram** instead of plain code text.

## 3. How It Works

The rendering pipeline integrates with VSCode's Markdown preview system:

1. **Plugin registration** -- Aelm registers a markdown-it plugin via the `markdown.markdownItPlugins` contribution point in its extension manifest.
2. **Block detection** -- The plugin intercepts fenced code blocks with the `aelm` info string during Markdown parsing.
3. **WASM rendering** -- The code block content is passed to the Aelm WASM engine, which parses the DSL, runs the layout and routing algorithms, and produces an SVG output.
4. **Fallback** -- If the WASM engine is not yet loaded or an error occurs during rendering, the plugin falls back to a standard syntax-highlighted code block so content is never lost.

## 4. Theme Support

The rendered SVG circuit diagrams adapt to VSCode's active color theme:

- **Light themes** -- Components and text render in dark colors against the light preview background.
- **Dark themes** -- Components and text render in light colors against the dark preview background.

Theme-aware colors are applied to component outlines, pin markers, wire paths, and label text. The SVG uses CSS custom properties that respond to VSCode's theme variables.

## 5. Limitations

- **WASM dependency** -- The Aelm extension must be activated and the WASM engine loaded before diagrams can render. If you open a Markdown file before the extension activates, refresh the preview after activation.
- **Static output** -- The rendered diagram is a static SVG image. Interactive features available in the Custom Editor (pan, zoom, click-to-select) are not available in the Markdown preview.
- **Self-contained blocks** -- Part definitions must be included within the code block itself, or made available via `use` import statements that the WASM engine can resolve.
- **No .astyle support** -- Markdown code blocks always use the default styling. Custom `.astyle` themes cannot be applied to embedded diagrams.

## 6. Use Cases

### Circuit Documentation

Embed schematics directly in your project's README.md so that circuit designs are visible alongside the documentation:

````markdown
# Power Supply Module

The following circuit shows the voltage regulator configuration:

```aelm
module PowerSupply {
    instances {
        U1: LM7805()
        C1: Capacitor(value: 100n)
        C2: Capacitor(value: 10u)
    }
    connections {
        U1.input -> C1.p1
        U1.output -> C2.p1
        C1.p2 -> U1.gnd
        C2.p2 -> U1.gnd
    }
}
```
````

### Design Notes

Keep engineering notes with inline schematics for design reviews and team communication.

### Technical Specifications

Write specifications that include the exact circuit topology, ensuring the documentation and the design stay in sync.

---

See also:

- [Editor Overview](Editor-Overview) -- General editor features and view modes
- [Editor LSP](Editor-LSP) -- Language Server Protocol features
- [DSL Overview](DSL-Overview) -- The Aelm circuit description language
- [Getting Started](Getting-Started) -- First steps with Aelm
