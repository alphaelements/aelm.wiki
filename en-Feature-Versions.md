# Feature Versions

This page is the **feature → version catalog** that complements
[Compatibility Matrix](en-Compatibility). It maps each public AELM
feature to the toolchain release in which it was introduced (and,
when applicable, the release in which it was deprecated or removed).

## Why this catalog exists

A `.aelm` / `.alib` file declares the toolchain release it was
authored under via the `# aelm-version: <semver>` header. By itself
the header is just a label. To turn that label into a useful
*compatibility check* — "this file uses block diagrams, which require
0.1.5+, but it declares 0.1.0 — bump the header" — the toolchain
needs to know which features were introduced when. That's what this
catalog is for.

## How it is consumed

* **Today (v0.2.x)**: this catalog is documentation only. The
  `# aelm-version:` header is enforced (as a warning that becomes
  an error in v0.3.0) but its value is not yet cross-checked
  against the features the file actually uses.
* **v0.3.0 (planned, BD-Versioning §3.4 Phase 2)**: the parser
  exports a `FeatureSet` for every parsed file, a lefthook pre-push
  gate verifies "the file's declared version ≥ max(introduction
  versions of every feature in the FeatureSet)", and a CLI
  diagnostic lands on the offending file with a one-line fix:
  *"this file uses block diagrams (introduced in 0.1.5) but declares
  aelm-version 0.1.0 — bump the header or remove the feature."*

## Catalog

The columns:

| Column | Meaning |
|---|---|
| **Feature** | A user-visible AELM construct or built-in name. |
| **Introduced** | First toolchain release in which the feature is available. |
| **Deprecated** | Release in which the feature was marked deprecated (a warning fires). |
| **Removed** | Release in which the feature was removed (parsing fails). |
| **Notes** | Brief reference to the spec or wiki section. |

### Language constructs

| Feature | Introduced | Deprecated | Removed | Notes |
|---|---|---|---|---|
| `module { instances {} connections {} }` (core schematic syntax) | `0.1.0` | — | — | [DSL Module Definition](en-DSL-Module-Definition) |
| `part { pins {} symbol: … }` (part definition) | `0.1.0` | — | — | [DSL Part Definition](en-DSL-Part-Definition) |
| `use "<path>"` import statement | `0.1.0` | — | — | [DSL Connections](en-DSL-Connections) |
| `module Hierarchy { instances { Sub: SubModule } }` (hierarchical instantiation) | `0.1.0` | — | — | [Hierarchy](en-DSL-Module-Definition) |
| `library { name: … aelm_version: … }` metadata header | `0.1.0` | — | — | [Library Publishing Guide](en-Library-Publishing-Guide) |
| Block-diagram primitives (`block`, `flow_node`, stereotypes) | `0.2.0` | — | — | [Block & Flow Diagrams](en-DSL-Block-Diagram) |
| `bundles {}` block (bundle ports and `==` connections) | `0.2.0` | — | — | [Port Bundles](en-DSL-Port-Bundle) |
| Multi-unit IC (`ic(left, right)` with per-unit overrides) | `0.2.0` | — | — | [DSL Module Definition](en-DSL-Module-Definition) |
| Inline `style {}` blocks on instances | `0.2.0` | — | — | [Style Reference](en-Style-Reference) |
| `# aelm-version: <semver>` file header | `0.2.1` | — | — | [Compatibility Matrix](en-Compatibility) |
| Connector pin overrides (per-instance `pins: { canonical: alias }`) | `0.3.1` | — | — | [DSL Module Definition](en-DSL-Module-Definition) |
| Per-instance `show_pin_labels: bool` | `0.3.1` | — | — | [DSL Module Definition](en-DSL-Module-Definition) |
| Net taps (`<id>: net <NetName>`) + `nets { N: type { symbol: ... } }` | `0.3.1` | — | — | [DSL Connections — Net Taps](en-DSL-Connections#net-taps--shared-power--gnd-symbols) |
| Plot block (`plots {}` with function / CSV / sample traces) | `0.4.0` | — | — | [DSL Plot](en-DSL-Plot) |
| Net tap per-tap symbol override (`G2: net GND { symbol: gnd_triangle }`) | `0.4.2` | — | — | [DSL Connections — Per-tap symbol override](en-DSL-Connections#per-tap-symbol-override-v042) |
| Net `label_only: true` (text-only labels, no flag glyph) | `0.4.2` | — | — | [DSL Connections — Label-only nets](en-DSL-Connections#label-only-nets-v042) |
| Net tap `label_offset: (dx, dy)` (per-tap label nudging + interactive drag) | `0.4.2` | — | — | [DSL Connections — Label position offset](en-DSL-Connections#label-position-offset-v042) |
| Bare net-ref nearest-tap routing (`-> GND` resolves to closest tap) | `0.4.2` | — | — | [DSL Connections — Authoring tips](en-DSL-Connections#authoring-tips) |
| Auto-migration of legacy flag instances (`GND1: GND` → net tap) | `0.4.2` | — | — | [DSL Connections — Authoring tips](en-DSL-Connections#authoring-tips) |
| Annotation `figures {}` block (line / rect / circle / etc.) | `0.4.2` | — | — | [DSL Figure](en-DSL-Figure) |
| Parametric curve figure (`parametric` keyword) | `0.4.2` | — | — | [DSL Figure — Parametric](en-DSL-Figure#parametric) |
| Pattern / mirror figure (`pattern` / `mirror` keyword) | `0.4.2` | — | — | [DSL Figure — Pattern & Mirror](en-DSL-Figure#pattern--mirror) |
| Calc block (`calcs {}` with `var` / `formula` entries, interactive evaluation) | `0.5.0` | — | — | [DSL Calc](en-DSL-Calc) |
| Net tap auto-bind (`bind` / `bind(radius: N)` keyword on net taps) | `0.7.0` | — | — | [DSL Connections — Net Taps](en-DSL-Connections#net-taps--shared-power--gnd-symbols) |
| Field display overrides (`fields { <field_id>: { visible: ..., offset: ..., ... } }`) | `0.7.0` | — | — | [DSL Fields](en-DSL-Fields) |
| Timing block (`timing {}` with `timing_chart` digital waveforms) | `0.7.0` | — | — | [DSL Timing](en-DSL-Timing) |

The plot block includes several sub-features, all introduced in `0.4.0`: [samples raw form](en-DSL-Plot#inline-samples) (bare `x, y` rows), [external `.astyle` cascade](en-Style-Reference#plot) (`plot { ... }` pseudo-element), and [canvas interactivity](en-DSL-Plot#interactivity) (drag + lock).

### Built-in symbols

The 38 built-in symbol templates are all present from `0.2.0`. Any
future addition or removal lands here as a row.

| Family | Templates | Introduced |
|---|---|---|
| Passives | `resistor`, `capacitor`, `inductor`, `fuse`, `ferrite_bead`, `potentiometer`, `transformer`, `battery`, `regulator_3pin` | `0.1.0` |
| Diodes / transistors | `diode`, `led`, `zener`, `schottky`, `tvs`, `transistor_npn`, `transistor_pnp`, `transistor_nmos`, `transistor_pmos`, `transistor_nmos_enh`, `transistor_nmos_dep`, `transistor_pmos_enh`, `transistor_pmos_dep` | `0.1.0` |
| Op-amps | `op_amp`, `op_amp_signal`, `op_amp_power` | `0.1.0` |
| ICs / connectors / crystals | `ic`, `connector`, `crystal` | `0.1.0` |
| Power / ground flags | `power_flag`, `power_arrow`, `gnd_flag`, `gnd_triangle`, `gnd_earth`, `gnd_protective` | `0.1.0` |
| Block-diagram shapes | `block_rect`, `block_rounded_rect`, `block_circle`, `block_hexagon`, `block_cloud`, `block_parallelogram` | `0.2.0` |
| Stereotypes | `actor`, `database`, `cylinder`, `queue`, `antenna`, `display_monitor`, `sensor`, `server`, `storage_disk` | `0.2.0` |
| Signal sources | `oscillator_block`, `signal_generator`, `clock_source`, `noise_source` | `0.2.0` |
| Flow-chart shapes | `flow_start`, `flow_end`, `flow_process`, `flow_decision`, `flow_io`, `flow_subprocess`, `flow_connector`, `flow_document`, `flow_delay`, `flow_manual` | `0.2.0` |
| Measurement instruments | `voltmeter`, `ammeter`, `ohmmeter`, `oscilloscope_probe`, `test_point` | `0.2.0` |
| Ideal sources | `voltage_source_dc`, `voltage_source_ac`, `current_source_dc`, `current_source_ac`, `vcvs`, `vccs`, `ccvs`, `cccs` | `0.2.0` |
| Switches / relays | `switch_spst`, `switch_spdt`, `switch_dpdt`, `relay_coil`, `relay_contact` | `0.2.0` |
| Optical | `photodiode`, `phototransistor`, `optocoupler` | `0.2.0` |
| Thermal | `thermistor_ntc`, `thermistor_ptc`, `thermocouple` | `0.2.0` |
| Transducers | `motor_dc`, `motor_ac`, `speaker`, `buzzer`, `microphone` | `0.2.0` |
| Antennas (electrical) | `antenna_monopole`, `antenna_dipole`, `antenna_loop` | `0.2.0` |

### CLI subcommands

| Subcommand | Introduced | Notes |
|---|---|---|
| `aelm export-svg` | `0.1.0` | Legacy alias for `aelm render --format svg` since `0.2.1`. |
| `aelm export-png` | `0.1.0` | Legacy alias for `aelm render --format png` since `0.2.1`. |
| `aelm check` | `0.1.0` | Parse + DRC. |
| `aelm fmt` | `0.1.0` | `.aelm` source formatter. |
| `aelm parse` | `0.1.0` | JSON parse dump. |
| `aelm layout` | `0.1.0` | JSON layout dump. |
| `aelm apply-*` | `0.2.0` | Reverse-sync mutations (move / lock / rotate / mirror / wire-reconnect / add-connection / update-waypoints / delete-connection). |
| `aelm lib validate` / `lib compile` | `0.2.0` | Library authoring tools. |
| `aelm render` (unified backend, `--format svg/png`, `--embed-font`) | `0.2.1` | [BD-Render-Backend](BD-Render-Backend.md). |
| `aelm migrate` | `0.2.1` | Adds `# aelm-version: <semver>` header. |

## How to update

When a feature is added, deprecated, or removed:

1. Add or update a row above with the matching `Introduced` /
   `Deprecated` / `Removed` release.
2. Mirror the change to [`ja-Feature-Versions`](ja-Feature-Versions).
3. If the change is a removal, the `# aelm-version:` of any file
   that uses the feature must declare a release before the removal.

Stage 2 (v0.3.0) will mechanise this: the parser will export the
`FeatureSet` of each file, and a lefthook gate will refuse to push
when a file's declared version pre-dates a feature it uses. Until
then this catalog is the human-curated source of truth.
