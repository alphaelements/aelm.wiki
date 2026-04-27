# CLI Reference

> **[Japanese version / 日本語版](ja-CLI-Reference.md)**

## Overview

`aelm` is the command-line tool for building, checking, and exporting electronic circuits outside VSCode. It provides all core operations — parsing, validation, formatting, and rendering — as standalone commands.

## Installation

### From Source

```bash
git clone https://gitlab.home/apro/eda/aelm.git
cd aelm
cargo install --path crates/aelm-cli
```

### Via Cargo

```bash
cargo install aelm
```

## Global Flags

| Flag | Description |
|------|-------------|
| `-v` / `--verbose` | Increase verbosity. Stackable: `-v` = Info, `-vv` = Debug, `-vvv` = Trace |
| `-L` / `--library-dir <DIR>` | Register an extra library search directory for `use "..."` resolution. Repeatable. Consulted after `base_dir` but before `.aproj` `libraries {}` entries and `AELM_LIBRARY_PATH`. Accepts `~` and `${VAR}` references |
| `--ignore-version` | Suppress `E_LIB_001` diagnostics emitted when an imported library's `library.aelm_version` requirement is not satisfied by the running AELM (#134-P3). Malformed requirements (`E_LIB_002`) are still surfaced |

## Environment Variables

| Variable | Description |
|----------|-------------|
| `AELM_LIBRARY_PATH` | PATH-formatted list of extra library search directories (OS-native separator: `:` on Unix, `;` on Windows). Consulted after CLI `-L` flags and `.aproj` libraries. Paths may contain `~` and `${VAR}` |
| `AELM_STDLIB_PATH` | Override the standard library location |

## Library Path Resolution

The resolver walks the following ordered list of directories when processing a `use "..."` statement; the first directory that contains a matching file wins:

1. The directory of the file containing the `use` statement (`base_dir`)
2. CLI `-L` / `--library-dir` entries (in listed order)
3. `.aproj` `libraries {}` entries (in declaration order)
4. `AELM_LIBRARY_PATH` split paths (in listed order)
5. The standard library (`stdlib/`)

See [DSL Project Configuration](en-DSL-Project-Config#libraries-issue-134) for `.aproj` syntax and the `library {}` file header.

## Commands

### `render`

Render a circuit through the unified `Backend` trait (BD-Render-Backend §9). Native Rust path through `SvgBackend` (default) or `PngBackend` (`--format png`) — the same single source of truth used by the WebView and the npm `@alphaelements/aelm-renderer` package.

```bash
aelm render input.aelm [-o output.{svg,png}] [--format svg|png] [--dpi 300] \
                        [--theme light|dark] [--background theme|none|#RRGGBB] \
                        [--margin 5.0] [--grid] [-m module_name] [-s style.astyle]
```

| Flag | Description |
|------|-------------|
| `input` | Input `.aelm` file (or `-` for stdin; omit for stdin too) |
| `-o, --output` | Output file path (default: `<input>.{svg,png}` based on format, or stdout when reading stdin) |
| `--format` | `svg` (default) or `png`. PNG goes through `PngBackend` (tiny-skia direct rasterisation) |
| `--dpi` | PNG resolution in DPI (default: `300`, only used with `--format png`) |
| `--theme` | `light` (default) or `dark` |
| `--background` | `theme` (matches `--theme`), `none` (transparent), or a hex colour like `#RRGGBB` / `#RGB` |
| `--margin` | Margin around the diagram in mm (default: `5`) |
| `--grid` | Include the background grid (off by default — keeps file size proportional to the diagram) |
| `-m, --module` | Render specific module (default: first module) |
| `-s, --style` | Apply custom `.astyle` stylesheet |

The `render` subcommand reaches the same `SvgBackend` / `PngBackend` implementations that `aelm export-svg`, `aelm export-png`, the WASM `render_to_svg` / `render_to_canvas` APIs, and `@alphaelements/aelm-renderer` use. Output is byte-equivalent to those paths modulo BD-Render-Backend §3 explicit-attribute differences.

### `export-svg`

Export circuit as SVG vector image. Same `SvgBackend` engine as `render` — kept for shell-script compatibility.

```bash
aelm export-svg input.aelm [-o output.svg] [--grid] [-m module_name] [-s style.astyle]
```

| Flag | Description |
|------|-------------|
| `input` | Input `.aelm` file (required) |
| `-o, --output` | Output file path (default: stdout or input-based name) |
| `--grid` | Include grid lines in output |
| `-m, --module` | Render specific module (default: first module) |
| `-s, --style` | Apply custom `.astyle` stylesheet |

**Choosing between `render` and `export-svg`**: `render` is the recommended new entry point — it adds `--theme`, `--background`, `--margin`, and stdin input. `export-svg` is preserved for existing scripts and remains supported.

### `export-png`

Export circuit as PNG raster image.

```bash
aelm export-png input.aelm [-o output.png] [--dpi 300] [--grid] [-m module_name] [-s style.astyle]
```

| Flag | Description |
|------|-------------|
| `--dpi` | Resolution in DPI (default: 300) |
| `-o, --output` | Output file path (default: input-based name) |
| `--grid` | Include grid lines in output |
| `-m, --module` | Render specific module (default: first module) |
| `-s, --style` | Apply custom `.astyle` stylesheet |

### `check`

Run parse and DRC validation.

```bash
aelm check input.aelm
```

Outputs diagnostics (errors, warnings) to stderr. Exit code: `0` = clean, `1` = errors found.

### `fmt`

Format `.aelm` source file.

```bash
aelm fmt input.aelm [--check]
```

| Flag | Description |
|------|-------------|
| `--check` | Check if file is formatted (exit 1 if not, don't modify) |

Without `--check`, reformats the file in-place.

### `parse`

Dump parse result as JSON (debug/inspection).

```bash
aelm parse input.aelm
```

Outputs the parsed AST as JSON to stdout. Useful for debugging parser behavior.

### `layout`

Dump layout result as JSON (debug/inspection).

```bash
aelm layout input.aelm [-m module_name]
```

| Flag | Description |
|------|-------------|
| `-m, --module` | Target module (default: first module) |

Outputs the computed layout (component positions, wire routes) as JSON to stdout.

## Usage Examples

```bash
# Render circuit to SVG (recommended new entry point)
aelm render my_circuit.aelm -o my_circuit.svg

# Render to PNG via PngBackend (tiny-skia direct, no SVG intermediate)
aelm render my_circuit.aelm --format png --dpi 300 -o my_circuit.png

# Render with dark theme
aelm render my_circuit.aelm --theme dark -o my_circuit_dark.svg

# Pipe-friendly: read source from stdin, write SVG to stdout
cat my_circuit.aelm | aelm render - > my_circuit.svg

# Legacy export-svg (same engine, fewer flags)
aelm export-svg my_circuit.aelm -o my_circuit.svg

# Export with custom style and grid
aelm export-svg my_circuit.aelm -s dark_theme.astyle --grid

# Export high-resolution PNG
aelm export-png my_circuit.aelm -o my_circuit.png --dpi 600

# Check for errors
aelm check my_circuit.aelm

# Format source code
aelm fmt my_circuit.aelm

# Check formatting without modifying
aelm fmt my_circuit.aelm --check

# Verbose output for debugging
aelm -vvv check my_circuit.aelm

# Dump parse tree as JSON
aelm parse my_circuit.aelm

# Dump layout for a specific module
aelm layout my_circuit.aelm -m PowerSupply
```

### `lib validate` (#134-P3)

Lint one or more `.alib` files for publishable-library quality.

```bash
aelm lib validate <path> [--strict]
```

| Flag | Description |
|------|-------------|
| `<path>` | `.alib` file, or a directory to search recursively |
| `--strict` | Promote metadata warnings (L001, L002) to errors |

Lint rules:

| Code  | Meaning                                               | Default severity |
|-------|-------------------------------------------------------|------------------|
| L001  | missing `library {}` header                           | warning          |
| L002  | `library.name` is empty                               | warning          |
| L003  | custom symbol pin position is off-grid                | error            |
| L004  | duplicate custom-symbol name                          | error            |
| L005  | duplicate part name                                   | error            |
| L006  | part references an unknown symbol template            | error            |

### `lib compile` (#134-P3)

Convert between SVG subset, AELM DrawCommand JSON, and `.alib` `symbol {}` blocks.

```bash
aelm lib compile <src> [-o <out>] [--to-json] [--to-aelm]
```

| Flag | Description |
|------|-------------|
| `<src>` | Input `.svg`, `.alib`, or `.json` |
| `-o, --output` | Output file. When omitted, writes to stdout |
| `--to-json` | Force conversion to AELM DrawCommand JSON |
| `--to-aelm` | Force conversion to `.alib` `symbol {}` blocks |

The SVG subset accepts `<line>`, `<rect>`, `<circle>`, `<polyline>`, `<polygon>`, and `<g>` elements plus `<aelm:pin>` / `<aelm:label-anchor>` under the `http://aelm.dev/ns` namespace. Unsupported elements abort the conversion.

## Embedded Stdlib (#134-P3)

The `aelm` binary ships with the standard library baked in via `include_dir!`. When no filesystem stdlib is reachable (no `stdlib/` next to `.aproj`, no `AELM_STDLIB_PATH`, no `stdlib/` adjacent to the binary), the embedded copy is materialized into `$TMPDIR/aelm-embedded-stdlib/` on first use and appended to the resolver's library paths — so bare `use "stdlib/parts/passive.alib"` imports keep working out of the box.

Filesystem stdlib still wins when present, so forking the stdlib for experimentation is unchanged.

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Error (parse failure, DRC violation, or format check failure) |

## See Also

- [CLI Apply Commands](CLI-Apply-Commands.md) — Debug commands for programmatic file modification
- [DSL Overview](DSL-Overview.md) — AELM DSL syntax reference
- [Style Reference](Style-Reference.md) — `.astyle` stylesheet format
