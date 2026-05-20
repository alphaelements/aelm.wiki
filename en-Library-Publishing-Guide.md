# Library Publishing Guide

> **[Japanese version / 日本語版](ja-Library-Publishing-Guide.md)**

This guide describes how to publish a parts library so that third parties can install and `use` it in their AELM circuits. Introduced in `0.2.0`.

## Naming Convention

Use the reverse-DNS-style prefix `@aelm/<name>` for the library name declared in its `library {}` header:

```
library {
    name: "@aelm/analog-basic"
    version: "0.1.0"
    license: "MIT OR Apache-2.0"
    authors: ["Alice", "Bob"]
    aelm_version: ">=0.1.0"
}
```

The `name` must be unique across the libraries a consumer imports. `version` follows [semver](https://semver.org/). `aelm_version` is a [VersionReq](https://docs.rs/semver/latest/semver/struct.VersionReq.html) that the AELM CLI enforces via `E_LIB_001` (see [CLI Reference](en-CLI-Reference.md#global-flags) — `--ignore-version` can temporarily silence it).

## Folder Structure

A minimal publishable layout:

```
my-library/
├── LICENSE
├── README.md
└── parts/
    ├── analog.alib
    └── digital.alib
```

Each `.alib` file starts with a `library {}` header. Put related parts and custom `symbol {}` blocks in the same file. Keep the directory layout shallow — consumers reference files via `use "<name>.alib"` once the directory is on their search path.

## MIT LICENSE Template

```
MIT License

Copyright (c) <YEAR> <AUTHOR>

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, ...
```

(Trim to the canonical MIT text when actually shipping.)

## README Template

```markdown
# @aelm/<name>

Short description of what the library provides.

## Install

Clone this repository somewhere and add it to your `.aproj`:

\`\`\`
libraries {
    my_lib: "./vendor/aelm-my-lib/parts"
}
\`\`\`

Or pass `-L path/to/parts` on the command line.

## Usage

\`\`\`
use "my_lib/analog.alib"

module Demo {
    instances {
        A1: OpAmp
    }
}
\`\`\`

## License

MIT OR Apache-2.0.
```

## Publishing to GitHub

1. Create a repository `@aelm/<name>` on GitHub under your org.
2. Tag releases with `v0.1.0`, `v0.1.1`, … matching `library.version`.
3. Consumers install via `git clone` or git submodule — AELM has no central registry in Phase 3.

## Consuming a Library

Three ways a consumer can point AELM at the library:

- `-L /path/to/parts` on the CLI (per-invocation).
- `libraries { my_lib: "/path/to/parts" }` in `.aproj` (per-project).
- `AELM_LIBRARY_PATH=/path/to/parts` env var (per-shell).

See [DSL Project Configuration](en-DSL-Project-Config.md) for the full `libraries {}` syntax.

## Validation

Before publishing, run the linter:

```bash
aelm lib validate ./parts
aelm lib validate ./parts --strict
```

The `--strict` flag promotes metadata warnings (missing `library {}` header, empty `library.name`) to errors. See the [CLI Reference](en-CLI-Reference.md#lib-validate-134-p3) for the full rule list.

## Authoring Custom Symbols from SVG

Authors designing glyphs in vector tools can compile an SVG subset into AELM DrawCommands:

```bash
aelm lib compile vendor-glyph.svg -o vendor-glyph.json
aelm lib compile vendor-glyph.json --to-aelm -o vendor-glyph.alib
```

Supported SVG elements: `<line>`, `<rect>`, `<circle>`, `<polyline>`, `<polygon>`. Pins are marked with `<aelm:pin name="..." x="..." y="..." direction="left|right|up|down"/>` under `xmlns:aelm="http://aelm.dev/ns"`.

See [Symbol Authoring](en-Symbol-Authoring.md) for the full `symbol {}` DSL.

## Versioning Policy

- Patch (`0.1.0` → `0.1.1`): no breaking changes to part names, pin names, symbol geometry, or metadata. Safe to adopt by any consumer.
- Minor (`0.1.x` → `0.2.0`): additions to the library (new parts, new symbol variants) without removal or rename.
- Major (`0.x.y` → `1.0.0`): any breaking change. Bump `aelm_version` if the change depends on a newer AELM.

Consumers use `^0.1` or `>=0.1.0, <0.2.0` style requirements in their own `library {}` headers when re-exporting.
