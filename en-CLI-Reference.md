# CLI Reference

> **[Japanese version / 日本語版](ja-CLI-Reference.md)**

## Overview

`aelm` is the command-line tool for building, checking, and exporting electronic circuits outside VSCode. It provides all core operations — parsing, validation, formatting, and rendering — as standalone commands.

## Installation

### From Source

```bash
git clone https://github.com/alphaelements/aelm.git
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
| `--ignore-version` | Suppress `E_LIB_001` diagnostics emitted when an imported library's `library.aelm_version` requirement is not satisfied by the running AELM. Malformed requirements (`E_LIB_002`) are still surfaced |
| `--json` | Emit structured JSON instead of human-readable text. Supported by `parse`, `check`, `fmt`, `layout`, `lib validate`, and all `apply-*` commands (the `pipeline` command always emits JSON). See [JSON Output & MCP Integration](#json-output--mcp-integration) |
| `--dry-run` | Write the modified source to stdout without touching the file. Meaningful for `apply-*` and `fmt`; ignored by other commands |

## JSON Output & MCP Integration

The CLI is designed to be driven by automated agents (e.g. an MCP server) without temp files or stderr scraping. Two facilities make this possible:

- **`--stdin`** — `parse`, `check`, `fmt`, and `layout` read the source from stdin instead of a file path. (`render` uses the `-` sentinel or an omitted positional for the same purpose.)
- **`--json`** — every supporting command wraps its result in a single, uniform envelope:

```json
{
  "success": true,
  "data": { "...command-specific..." },
  "diagnostics": [
    {
      "code": "DRC-E001",
      "severity": "error",
      "message": "Unconnected pin: R1.p2",
      "span": { "line": 15, "column": 5, "length": 5 }
    }
  ]
}
```

- `success` is `false` when any `error`-severity diagnostic is present.
- `data` is `null`/absent or command-specific (see each command below).
- `diagnostics[].span` uses `line` / `column` (both 1-based) and `length` (in bytes).

JSON always goes to **stdout**; human-readable diagnostics (when `--json` is *not* used) go to **stderr**. This separation lets a consumer parse stdout as JSON unconditionally. Exit codes are unchanged: a command that finds errors still exits non-zero even when it emitted a JSON envelope first.

## Environment Variables

| Variable | Description |
|----------|-------------|
| `AELM_LIBRARY_PATH` | PATH-formatted list of extra library search directories (OS-native separator: `:` on Unix, `;` on Windows). Consulted after CLI `-L` flags and `.aproj` libraries. Paths may contain `~` and `${VAR}` |
| `AELM_STDLIB_PATH` | Override the standard library location |
| `AELM_TYPST_BIN` | External Typst CLI used by `aelm doc build` / `doc export` (overridden by `--typst-bin`) |
| `AELM_FONT_PATHS` | `:`-separated extra font directories for `aelm doc` (merged with `--font-path`) |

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
aelm check --stdin            # read source from stdin
aelm check input.aelm --json  # structured output
```

| Flag | Description |
|------|-------------|
| `input` | Input `.aelm` file (omit when using `--stdin`) |
| `--stdin` | Read source from stdin instead of a file |
| `--json` | Emit a JSON envelope. `data.summary` = `{ error_count, warning_count }`; every parse/DRC/feature-version diagnostic is in `diagnostics[]` |
| `--strict-feature-version` | Promote the "header older than features used" warning to an error |

Without `--json`, diagnostics go to stderr. Exit code: `0` = clean (or warnings only), non-zero = errors found. With `--json`, the envelope is printed to stdout *and* the exit code still reflects errors.

### `fmt`

Format `.aelm` source file.

```bash
aelm fmt input.aelm                 # in-place (default)
aelm fmt input.aelm --check         # verify only
cat input.aelm | aelm fmt --stdin   # pipe → stdout
aelm fmt input.aelm -o -            # format to stdout, file untouched
aelm fmt input.aelm --json          # { formatted, changed }
```

| Flag | Description |
|------|-------------|
| `input` | Input `.aelm` file (omit when using `--stdin`) |
| `--stdin` | Read source from stdin and write formatted output to stdout |
| `--check` | Check if file is formatted (exit 1 if not, don't modify) |
| `-o, --output` | Output file. Use `-` to write to stdout without modifying the input |
| `--json` | Emit a JSON envelope with `data.formatted` (the formatted source) and `data.changed` (whether it differed) |

Without `--check`, `--stdin`, `-o -`, or `--json`, `fmt` reformats the file in-place (unchanged legacy behavior).

### `parse`

Dump parse result as JSON (debug/inspection).

```bash
aelm parse input.aelm
aelm parse --stdin
aelm parse input.aelm --json   # wrap in the unified envelope
```

| Flag | Description |
|------|-------------|
| `input` | Input `.aelm` file (omit when using `--stdin`) |
| `--stdin` | Read source from stdin instead of a file |
| `--json` | Wrap the parse result (`parts`, `modules`, `bundles`, `library`) in the unified `{ success, data, diagnostics }` envelope. Without `--json`, the raw JSON object is printed as before |

### `layout`

Dump layout result as JSON (debug/inspection).

```bash
aelm layout input.aelm [-m module_name]
aelm layout --stdin
aelm layout input.aelm --json
```

| Flag | Description |
|------|-------------|
| `input` | Input `.aelm` file (omit when using `--stdin`) |
| `--stdin` | Read source from stdin instead of a file |
| `-m, --module` | Target module (default: first module) |
| `--json` | Wrap the layout result (`layout`, `routing`, `diagnostics`) in the unified envelope |

Outputs the computed layout (component positions, wire routes) as JSON to stdout.

### `pipeline`

Run multiple pipeline stages in a single process. The parse result is shared across stages, so `pipeline` is markedly faster than invoking `parse`, `check`, and `render` separately. Output is **always** the unified JSON envelope.

```bash
aelm pipeline input.aelm --stages parse,check
cat input.aelm | aelm pipeline --stdin --stages parse,check,render
aelm pipeline input.aelm --stages render --render-format png --dpi 150
```

| Flag | Description |
|------|-------------|
| `input` | Input `.aelm` file (omit when using `--stdin`) |
| `--stdin` | Read source from stdin instead of a file |
| `--stages` | Comma-separated stages: `parse`, `check`, `render` (default: `parse,check`) |
| `--render-format` | `svg` (default) or `png` for the render stage |
| `--dpi` | PNG resolution for the render stage (default: `300`) |
| `--theme` | `light` (default) or `dark` for the render stage |
| `-m, --module` | Module to render/lay out |
| `-s, --style` | `.astyle` stylesheet for the render stage |

`data` contains one key per requested stage:

- `parse` → `{ module_count, part_count, modules, parts }`
- `check` → `{ summary: { error_count, warning_count } }`
- `render` → `{ format, image_base64, width_px, height_px }`. For SVG, `image_base64` holds the raw SVG XML; for PNG, it holds standard base64-encoded PNG bytes.

```json
{
  "success": true,
  "data": {
    "parse": { "module_count": 1, "part_count": 1, "modules": [], "parts": [] },
    "check": { "summary": { "error_count": 0, "warning_count": 1 } },
    "render": { "format": "svg", "image_base64": "<svg ...>", "width_px": 466, "height_px": 226 }
  },
  "diagnostics": []
}
```

### `parts`

Browse the part catalog from the standard library and any user libraries. Useful for discovering available components without opening a library file.

```bash
aelm parts list                              # all parts, human-readable
aelm parts list --category passive --json    # filter by category
aelm parts info Resistor --json              # full part details
aelm parts info Resistor --render-symbol --json   # include inline symbol SVG
aelm parts search "cap" --limit 5 --json     # fuzzy search
aelm parts info MyPart --from ./vendor.alib  # load from a specific .alib
```

| Subcommand | Description |
|------------|-------------|
| `list [--category C]` | List all parts (stdlib + `-L` libraries) |
| `info <name> [--render-symbol] [--from FILE]` | Show pins, params, footprints, metadata, source |
| `search <query> [--limit N]` | Fuzzy match on name, description, categories, MPN |

Each JSON result carries a `source` (`stdlib` / `user`) and `source_file`. `--render-symbol` embeds the part's symbol as an inline SVG string under `symbol_svg`.

### `symbols`

Enumerate and render symbol templates — both the built-in templates and user-defined `symbol {}` blocks from scanned libraries.

```bash
aelm symbols list --json                     # all builtins + scanned customs
aelm symbols list --category passive         # filter by category
aelm symbols list --scan-project             # include adjacent .aproj libraries
aelm symbols info resistor --json            # pins, bbox, draw commands, SVG
aelm symbols info ic --params left=4 right=4 --json   # parametric symbol
aelm symbols render resistor -o resistor.svg # render to file (or stdout)
```

| Subcommand | Description |
|------------|-------------|
| `list [--category C] [--scan-project]` | List builtin + custom symbols, grouped by category |
| `info <name> [--params K=V,...] [--from FILE]` | Pins, bounding box, draw-command count, rendered SVG |
| `render <name> [-o FILE] [--params K=V,...]` | Render a template to standalone SVG |

Parametric symbols (`ic`, `connector`) accept `--params left=4 right=4`. Without `-o`, `render` writes SVG to stdout.

### `examples`

Browse the example circuits bundled with the toolchain.

```bash
aelm examples list --json                    # catalog with descriptions
aelm examples list --category flow           # filter by category
aelm examples get hello --json               # source text
aelm examples get hello --render --json      # source + rendered SVG
```

| Subcommand | Description |
|------------|-------------|
| `list [--category C]` | List examples (categories: `circuit`, `block`, `flow`, `gallery`, `math`, `calc`, `plot`, `figure`, `note`, `demo`) |
| `get <name> [--render]` | Return source; `--render` adds an SVG under `svg` |

### `export-drilldown`

Export a hierarchical block diagram as one SVG per module level, with each module-reference block linked to its child level's file.

```bash
aelm export-drilldown input.aelm --out-dir out/ [-m root_module] [-s style.astyle] [--json]
```

| Flag | Description |
|------|-------------|
| `input` | Top-level `.aelm` file |
| `--out-dir` | Output directory (created if missing) |
| `-m, --module` | Root module (default: the file's top module) |
| `-s, --style` | Apply custom `.astyle` stylesheet to every level |

Writes `<Module>.svg` for the root and every module reached through module references. The depth limit is fixed at 16 (the root is depth 1); there is no depth option and `--max-depth` is rejected. Unresolved references (`E_DDN_001`), cycles (`E_DDN_002`) and chains deeper than 16 (`E_DDN_003`) are reported as warnings on stderr, the remaining levels are still written, and the affected blocks get no link. With `--json`, stdout carries `{ success, data: { input, out_dir, root, files, levels[] }, diagnostics }`. See [[en-DSL-Block-Diagram]] §2.12.

### `doc`

Turn a Markdown document with embedded circuits into a PDF (`doc build`) or into Typst source plus SVG files (`doc export`). `![alt](file.aelm)` and `![alt](file.aproj)` references are rendered to SVG and embedded.

```bash
aelm doc build input.md [-o out.pdf] [-t template] [--out-dir dir] [--no-cache] [--json]
aelm doc export input.md [-t template] [--out-dir dir] [--no-cache] [--json]
```

Both subcommands also accept the compiler and font options:

| Flag | Description |
|------|-------------|
| `--typst-bin <PATH>` | Compile with an external Typst CLI (0.12.0 or newer) instead of the built-in compiler. Overrides `AELM_TYPST_BIN` |
| `--font-path <DIR>` | Extra font directory; repeatable and merged with `AELM_FONT_PATHS` |
| `--no-bundled-cjk-fonts` | Do not use the bundled Noto Sans JP; Latin and math fonts are kept |

The frontmatter keys `font` (alias of `font_sans`), `font_sans` and `font_serif` set the body font families. Japanese text renders without installed fonts because a Noto Sans JP subset is bundled.

| Code | Meaning |
|------|---------|
| `E_DOC_008` | No usable Typst compiler for a PDF build |
| `W_DOC_004` | The external Typst CLI is older than 0.12.0 or cannot be run; the built-in compiler is used |
| `W_DOC_005` | A requested font directory does not exist or cannot be read; it is skipped |
| `W_DOC_006` | A frontmatter font family is not installed, or no Japanese-capable font is available |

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

# --- MCP / scripting-friendly ---

# Validate from a pipe, structured output
cat my_circuit.aelm | aelm check --stdin --json

# Format a buffer without writing to disk
cat my_circuit.aelm | aelm fmt --stdin

# Preview a placement edit without modifying the file
aelm apply-move my_circuit.aelm R1 5.08 10.16 --dry-run

# Get the edit as structured source + diff
aelm apply-move my_circuit.aelm R1 5.08 10.16 --json

# Parse + check + render in a single process
cat my_circuit.aelm | aelm pipeline --stdin --stages parse,check,render
```

### `lib validate`

Lint one or more `.alib` files for publishable-library quality.

```bash
aelm lib validate <path> [--strict] [--json]
```

| Flag | Description |
|------|-------------|
| `<path>` | `.alib` file, or a directory to search recursively |
| `--strict` | Promote metadata warnings (L001, L002) to errors |
| `--json` | Emit a JSON envelope. `data` = `{ files_checked, error_count, warning_count, findings[] }`, where each finding is `{ file, code, severity, message }` |

Lint rules:

| Code  | Meaning                                               | Default severity |
|-------|-------------------------------------------------------|------------------|
| L001  | missing `library {}` header                           | warning          |
| L002  | `library.name` is empty                               | warning          |
| L003  | custom symbol pin position is off-grid                | error            |
| L004  | duplicate custom-symbol name                          | error            |
| L005  | duplicate part name                                   | error            |
| L006  | part references an unknown symbol template            | error            |

### `lib compile`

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

## Embedded Stdlib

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
