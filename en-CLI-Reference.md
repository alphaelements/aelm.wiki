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

### `export-svg`

Export circuit as SVG vector image.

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
# Export circuit to SVG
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

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Error (parse failure, DRC violation, or format check failure) |

## See Also

- [CLI Apply Commands](CLI-Apply-Commands.md) — Debug commands for programmatic file modification
- [DSL Overview](DSL-Overview.md) — Aelm DSL syntax reference
- [Style Reference](Style-Reference.md) — `.astyle` stylesheet format
