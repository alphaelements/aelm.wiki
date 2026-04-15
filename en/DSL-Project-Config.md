# DSL Project Configuration

> :book: [日本語版はこちら](../ja/DSL-Project-Config)

The `.aproj` file configures project-wide settings for an Aelm project. Each project has one `.aproj` file at its root, controlling grid layout, routing behavior, default component parameters, and Design Rule Check (DRC) policies.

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

The `routing` block controls how the auto-router connects nets between component pins. Aelm supports three routing strategies and provides fine-grained control over when to switch between wire connections and net labels.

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
| `bus_min_width` | integer | `3` | Minimum number of sequential pins required to form a bus when `bus_auto_detect` is enabled |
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

## Complete Example

A full `.aproj` file with all options specified:

```aproj
project {
    name: "AudioAmplifier"
    version: "2.1.0"
    stdlib_version: "0.1.0"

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

This configuration sets up a project called "AudioAmplifier" with standard grid spacing, automatic routing that uses net labels for power and ground nets, 0603 as the default footprint, and all DRC checks enabled.
