# Compatibility Matrix

Aelm ships as a coordinated toolchain. The Cargo workspace, the
VSCode extension, the `aelm` CLI, and the
`@alphaelements/aelm-renderer` npm package share one
**MAJOR.MINOR.PATCH** version — a single tag `v<semver>` produces all
four artifacts from the same source tree.

Use the row that matches the artifact you installed first; the other
columns in that row are the supported pairings.

## Toolchain matrix

| Aelm release | VSCode Extension | `@alphaelements/aelm-renderer` (npm) | `aelm` CLI | File header (`# aelm-version:`) | stdlib |
|---|---|---|---|---|---|
| **`0.2.1`** (current) | `0.2.1` | `0.2.1` (first lockstep release) | `0.2.1` | `0.2.1` | 38 builtin templates |
| `0.2.0` | `0.2.0` | unreleased | `0.2.0` | `0.2.1` (back-ported header) | 38 builtin templates |
| `0.1.x` | `0.1.x` | unreleased | `0.1.x` | n/a (header introduced in 0.2.1) | earlier stdlib |

Earlier 0.x.y releases (before `0.2.1`) shipped only the VSCode
extension and the CLI. The renderer npm package joined the lockstep
at `0.2.1` (see
[CHANGELOG](https://github.com/alphaelements/aelm/blob/main/web/renderer/CHANGELOG.md)).

## File header (`# aelm-version:`)

Every `.aelm` and `.alib` file declares the AELM toolchain release
it was authored under via a comment at the top of the file:

```aelm
# aelm-version: 0.2.1
module Divider {
    instances {
        R1: Resistor(value: 10k)
        R2: Resistor(value: 10k)
    }
    connections {
        R1.b -> R2.a
    }
}
```

The header serves three roles:

1. **An older toolchain refuses a file written for a newer
   release** (it may use features it cannot parse).
2. **A newer toolchain still parses files written for an older
   release** — the conformance corpus at
   [`tests/conformance/baseline-0.2.1/`](https://github.com/alphaelements/aelm/tree/main/tests/conformance/baseline-0.2.1)
   is exercised by every release build to guarantee this.
3. **The wiki [Feature Versions](en-Feature-Versions) catalog**
   maps *features* → *introduction versions*, so a v0.3.0 lefthook
   gate (planned, BD-Versioning §3.4 phase 2) can verify that a
   file using a feature added in 0.3.0 declares
   `# aelm-version: 0.3.0` (or later).

Run `aelm migrate <file>` to add the header to a legacy `.aelm` /
`.alib` file. The diagnostic codes are `E_VERSION_001` (missing
header — Warning in 0.2.x, Error from 0.3.0) and `E_VERSION_002`
(unsupported / malformed — Error always).

## Stdlib (built-in symbol library) versions

The **stdlib** column is the version of the 38 built-in symbol
templates (`Resistor`, `Capacitor`, `OpAmp`, …). Pin layout, dimensions,
and electrical defaults are snapshot-tested per release; any change
to a built-in shows up as a major or minor bump and a CHANGELOG entry
under
[`crates/aelm-symbol`](https://github.com/alphaelements/aelm/tree/main/crates/aelm-symbol).

## Cross-version compatibility rules

- The renderer `0.x.y` is binary-compatible with the VSCode extension
  `0.x.y` of the same `MAJOR.MINOR`. Patch versions can mix.
- A `.aelm` file declaring `# aelm-version: 0.2.1` is guaranteed to
  parse on every `0.2.x` toolchain. The
  [`tests/conformance/baseline-0.2.1/`](https://github.com/alphaelements/aelm/tree/main/tests/conformance/baseline-0.2.1)
  corpus is exercised by every release build.
- Public Rust API of the published crates (`aelm-ir`, `aelm-parser`,
  `aelm-symbol`, `aelm-render`, `aelm-wasm`) is checked by
  `cargo-semver-checks` on every push, so a non-major release cannot
  silently break downstream Rust consumers.

## How releases are cut

`scripts/release.sh <patch|minor|major>` is the only sanctioned way
to advance the version. It:

1. Verifies all four manifests are aligned at the current version.
2. Bumps `Cargo.toml`, `vscode-extension/package.json`, and
   `web/renderer/package.json` together.
3. Refreshes the lockfiles.
4. Commits as `chore(release): v<new>` and tags `v<new>`.

The GitLab tag pipeline then runs:

- `verify-tag-matches-version` — re-asserts that all three manifests
  match the tag.
- `release-github` — uploads the `.vsix` to the GitHub release.
- `publish-marketplace` — pushes the `.vsix` to the VS Code Marketplace.

`@alphaelements/aelm-renderer` publish to npm is currently a
maintainer-driven step (it requires a one-time `npm login`); that
step will move into CI once the publish token is provisioned.

## Per-release CHANGELOGs

- Toolchain root: [`CHANGELOG.md`](https://github.com/alphaelements/aelm/blob/main/CHANGELOG.md)
- VSCode extension: [`vscode-extension/CHANGELOG.md`](https://github.com/alphaelements/aelm/blob/main/vscode-extension/CHANGELOG.md)
- Renderer npm package: [`web/renderer/CHANGELOG.md`](https://github.com/alphaelements/aelm/blob/main/web/renderer/CHANGELOG.md)
