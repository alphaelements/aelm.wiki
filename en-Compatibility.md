# Compatibility Matrix

Aelm ships as a coordinated toolchain. The Cargo workspace, the
VSCode extension, the `aelm` CLI, and the
`@alphaelements/aelm-renderer` npm package share one
**MAJOR.MINOR.PATCH** version — a single tag `v<semver>` produces all
four artifacts from the same source tree.

Use the row that matches the artifact you installed first; the other
columns in that row are the supported pairings.

## Toolchain matrix

| Aelm release | VSCode Extension | `@alphaelements/aelm-renderer` (npm) | `aelm` CLI | DSL Syntax | stdlib |
|---|---|---|---|---|---|
| **`0.2.1`** (current) | `0.2.1` | `0.2.1` (first lockstep release) | `0.2.1` | `v1` | `v1` (38 builtin templates) |
| `0.2.0` | `0.2.0` | unreleased | `0.2.0` | `v1` | `v1` |
| `0.1.x` | `0.1.x` | unreleased | `0.1.x` | `v1` | `v1` |

Earlier 0.x.y releases (before `0.2.1`) shipped only the VSCode
extension and the CLI. The renderer npm package joined the lockstep
at `0.2.1` (see
[CHANGELOG](https://github.com/alphaelements/aelm/blob/main/web/renderer/CHANGELOG.md)).

## DSL syntax versions

The **DSL Syntax** column refers to the structural grammar of `.aelm`
and `.alib` files. A file declares its syntax version with a header:

```aelm
# aelm-syntax: 1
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

| Syntax version | Introduced in | Status |
|---|---|---|
| `v1` | `0.2.1` | current (all `0.x.y` toolchains) |

Future toolchain releases may add `v2`, `v3`, … and continue to
parse all earlier syntax versions until a major release marks them
deprecated. See [DSL Syntax Versioning](en-DSL-Syntax-Versioning) for
the migration policy.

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
- A `.aelm` file written for syntax `v1` is guaranteed to parse on
  every `0.2.x` toolchain. The conformance corpus at
  [`tests/conformance/syntax-v1/`](https://github.com/alphaelements/aelm/tree/main/tests/conformance/syntax-v1)
  is exercised by every release build.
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
