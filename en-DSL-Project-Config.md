# DSL Project Configuration

> :book: [日本語版はこちら](ja-DSL-Project-Config)

The `.aproj` file configures project-wide settings for an AELM project. Each project has one `.aproj` file at its root, controlling grid layout, routing behavior, default component parameters, and Design Rule Check (DRC) policies.

## File Format

An `.aproj` file uses a JSON-like block syntax with a single top-level `project` block containing named sections:

```aproj
project {
    name: "MyProject"
    version: "1.0.0"
    stdlib_version: "0.1.0"
    grid { ... }
    routing { ... }
    defaults { ... }
    drc { ... }
}
```

### Top-Level Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Project name, used in titles and metadata |
| `version` | string | Yes | Project version (semver recommended) |
| `stdlib_version` | string | Yes | Version of the standard library (`std::`) this project depends on |
| `use_embedded_stdlib` | boolean | No (default `true`) | Allow the binary-bundled stdlib to satisfy `use "stdlib/parts/..."` when no filesystem `stdlib/` exists next to the `.aproj`. Set to `false` to force the project to declare its stdlib via `libraries {}` or a filesystem `stdlib/`. Added in #147. |

## `.aproj` is required when `use` statements are present (#147)

If a source file contains one or more `use` statements, a `.aproj` must exist **in the same directory as that source file**. There is no ancestor walk-up; an `.aproj` higher up the tree does not satisfy the contract. Missing `.aproj` produces the `E_PROJ_001` diagnostic consistently from the CLI, LSP, and the VSCode extension — previously the three tools disagreed on which project file applied.

Circuits that use only the built-in symbols (`resistor`, `transistor_npn`, ...) and no `use` statements keep working without an `.aproj`, preserving the Getting-Started sample UX.

## Grid Configuration

The `grid` block controls the schematic grid that governs component placement and alignment.

```aproj
grid {
    pitch_mm: 2.54
    subdivisions: 2
    visible: true
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `pitch_mm` | float | `2.54` | Grid spacing in millimeters. The default 2.54mm corresponds to the standard 100mil (0.1 inch) pitch used in through-hole electronics |
| `subdivisions` | integer | `2` | Number of sub-grid divisions between major grid lines. A value of 2 creates a half-pitch sub-grid (1.27mm) |
| `visible` | boolean | `true` | Whether the grid is displayed in the schematic editor |

## Routing Configuration

The `routing` block controls how the auto-router connects nets between component pins. AELM supports three routing strategies and provides fine-grained control over when to switch between wire connections and net labels.

```aproj
routing {
    mode: Auto
    max_crossings: 2
    max_distance: 15
    quality_threshold: 0.3
    power_nets: Auto
    gnd_nets: Auto
    bus_auto_detect: true
    bus_min_width: 3
    label_group_auto_detect: false
    rip_reroute_passes: 1
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `mode` | keyword | `Auto` | Routing strategy: `Auto` (router decides wire vs. label), `WireOnly` (always use wires), `LabelOnly` (always use net labels) |
| `max_crossings` | integer | `2` | Maximum number of wire crossings allowed before the router switches to a net label. Only applies in `Auto` mode |
| `max_distance` | integer | `15` | Maximum wire distance in grid units before the router switches to a net label. Only applies in `Auto` mode |
| `quality_threshold` | float | `0.3` | Quality score threshold (0.0--1.0). Routes scoring below this threshold are re-routed using net labels. Lower values are more permissive |
| `power_nets` | keyword | `Auto` | Rendering strategy for power nets: `Auto`, `Wire`, `Label`, or `Bus` |
| `gnd_nets` | keyword | `Auto` | Rendering strategy for ground nets: `Auto`, `Wire`, `Label`, or `Bus` |
| `bus_auto_detect` | boolean | `true` | When enabled, the router automatically groups sequential signal pins into buses |
| `bus_min_width` | integer | `3` | Minimum number of sequential pins required to form a bus when `bus_auto_detect` is enabled. Also the minimum member count for a label group |
| `label_group_auto_detect` | boolean | `false` | Opt-in. When enabled, sequentially-named, same-scope nets that rendered as net labels (e.g. `D0`..`D7`) are consolidated into one trunk line with per-signal taps instead of N separate floating labels. Power- and ground-classified nets are never consolidated, so distinct rails such as `VCC_1`/`VCC_2`/`VCC_3` keep their individual identity labels. Independent of `bus_auto_detect` |
| `rip_reroute_passes` | integer | `1` | Number of rip-up and reroute passes for congestion resolution. Higher values produce cleaner routing at the cost of longer processing time |

### Routing Mode Details

- **Auto** -- The router evaluates each connection and chooses wire or net label based on distance, crossing count, and quality score. This is the recommended mode for most projects.
- **WireOnly** -- All connections are drawn as wires. This can result in dense, hard-to-read schematics for complex circuits.
- **LabelOnly** -- All connections use net labels. This produces clean schematics but loses visual connection traceability.

## Defaults Configuration

The `defaults` block sets default values for component parameters that are not explicitly specified in part instances.

```aproj
defaults {
    footprint: "0603"
    tolerance: 5
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `footprint` | string | -- | Default component package/footprint (e.g., `"0603"`, `"0805"`, `"SOT-23"`) |
| `tolerance` | integer | -- | Default tolerance percentage for passive components |

## DRC Configuration

The `drc` block enables or disables specific categories of Design Rule Checks. Each flag controls one or more DRC rules identified by their error/warning codes.

```aproj
drc {
    check_unconnected: true
    check_power: true
    check_type_mismatch: true
    check_naming: true
    check_params: true
}
```

| Property | Type | Default | DRC Codes | Description |
|----------|------|---------|-----------|-------------|
| `check_unconnected` | boolean | `true` | DRC-E001 | Check for unconnected pins and floating nets |
| `check_power` | boolean | `true` | DRC-E002, DRC-E003 | Check for missing power connections and power net conflicts |
| `check_type_mismatch` | boolean | `true` | DRC-E004, DRC-E005, DRC-E006 | Check for pin type mismatches (e.g., output driving output, input left floating) |
| `check_naming` | boolean | `true` | DRC-E007, DRC-W005 | Check for naming convention violations and duplicate instance names |
| `check_params` | boolean | `true` | DRC-W006 | Check for missing or out-of-range component parameters |

### DRC Code Reference

| Code | Severity | Category | Description |
|------|----------|----------|-------------|
| DRC-E001 | Error | Unconnected | Unconnected pin or floating net |
| DRC-E002 | Error | Power | Missing power connection |
| DRC-E003 | Error | Power | Power net conflict (multiple drivers) |
| DRC-E004 | Error | Type mismatch | Output driving another output |
| DRC-E005 | Error | Type mismatch | Bidirectional pin conflict |
| DRC-E006 | Error | Type mismatch | Input pin left floating |
| DRC-E007 | Error | Naming | Duplicate instance name |
| DRC-W005 | Warning | Naming | Naming convention violation |
| DRC-W006 | Warning | Params | Missing or out-of-range parameter |

## Libraries (Issue #134)

The `libraries` block registers extra directories that the resolver should search when processing `use "..."` statements. This is how distributable parts libraries live outside the project tree.

```aproj
libraries {
    analog_basic: { path: "./libs/analog-basic" }
    digital:      { path: "${HOME}/aelm-libs/digital" }
    vendor_xyz:   { path: "/opt/aelm/vendor/xyz" }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `<name>` | identifier | — | Local identifier for the library entry. Currently informational; reserved for future `use <name>::...` syntax |
| `path` | string | Yes | Filesystem path to the library directory. Accepts `~` (expanded to `$HOME`) and `${VAR}` references |

Paths are resolved relative to the directory containing the `.aproj` file, so `./libs/analog-basic` refers to `<project_root>/libs/analog-basic`.

### Resolution Precedence

Import paths in `use "..."` statements are searched in this order:

1. The directory of the file containing the `use` statement (`base_dir`)
2. CLI `--library-dir` / `-L` flags (repeatable, in listed order)
3. `.aproj` `libraries {}` entries (in declaration order)
4. `AELM_LIBRARY_PATH` environment variable (PATH-formatted; OS-native separator)
5. The standard library (`stdlib/` next to the `.aproj`, or the WASM-embedded copy when no on-disk `stdlib/` exists)

The first directory that contains a matching file wins. Duplicate paths (after `~` / `${VAR}` expansion and absolute-path normalization) are collapsed to the first occurrence.

**User libraries always outrank the embedded stdlib.** Steps 1–4 run before the stdlib (step 5), and the VSCode extension's WASM-embedded stdlib is consulted last as a fallback for filenames that match the embedded tree. If you ship your own `passive.alib` through `libraries {}` (or pass it via the `imports.files` map from the host), every `use "passive.alib"` in the project resolves to your override — the embedded version is never returned for that filename. This is exercised by `test_library_paths_override_embedded_stdlib` in `aelm-wasm` so the contract cannot regress silently.

### Entry Metadata in `.alib` Files

A `.alib` file distributed through this mechanism may declare a `library {}` header at the top of the file:

```
library {
    name: "@aelm/analog-basic"
    version: "0.1.0"
    license: "MIT"
    authors: ["Alice", "Bob"]
    aelm_version: ">=0.4.2"
}

part OpAmpGeneric { ... }
```

Phase 1 parses and stores this metadata (visible in `aelm parse` JSON output) but does not enforce semver compatibility. Enforcement of `aelm_version` against the running CLI / WASM build ships in a later phase.

## Complete Example

A full `.aproj` file with all options specified:

```aproj
project {
    name: "AudioAmplifier"
    version: "2.1.0"
    stdlib_version: "0.1.0"

    libraries {
        analog_basic: { path: "./libs/analog-basic" }
        digital:      { path: "${HOME}/aelm-libs/digital" }
    }

    grid {
        pitch_mm: 2.54
        subdivisions: 2
        visible: true
    }

    routing {
        mode: Auto
        max_crossings: 2
        max_distance: 15
        quality_threshold: 0.3
        power_nets: Label
        gnd_nets: Label
        bus_auto_detect: true
        bus_min_width: 3
        rip_reroute_passes: 2
    }

    defaults {
        footprint: "0603"
        tolerance: 5
    }

    drc {
        check_unconnected: true
        check_power: true
        check_type_mismatch: true
        check_naming: true
        check_params: true
    }
}
```

This configuration sets up a project called "AudioAmplifier" with standard grid spacing, two external part libraries wired through the resolver, automatic routing that uses net labels for power and ground nets, 0603 as the default footprint, and all DRC checks enabled.
