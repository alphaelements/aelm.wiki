# 互換性マトリクス

Aelm は **一つに揃ったツールチェーン**として配布されます。Cargo
workspace・VSCode 拡張・`aelm` CLI・`@alphaelements/aelm-renderer` npm
パッケージは同じ **MAJOR.MINOR.PATCH** バージョンを共有します — 1 つの
タグ `v<semver>` から 4 つの成果物が同じソースツリーで生成されます。

インストールした成果物の行を見れば、対応するほかのコンポーネントの
バージョンが分かります。

## ツールチェーンマトリクス

| Aelm release | VSCode Extension | `@alphaelements/aelm-renderer` (npm) | `aelm` CLI | ファイルヘッダー (`# aelm-version:`) | stdlib |
|---|---|---|---|---|---|
| **`0.2.1`** (現行) | `0.2.1` | `0.2.1` (初回ロックステップリリース) | `0.2.1` | `0.2.1` | 38 ビルトイン |
| `0.2.0` | `0.2.0` | 未公開 | `0.2.0` | `0.2.1`（後付けヘッダー） | 38 ビルトイン |
| `0.1.x` | `0.1.x` | 未公開 | `0.1.x` | n/a（ヘッダーは 0.2.1 で導入） | より古い stdlib |

`0.2.1` 以前のリリースは VSCode 拡張と CLI のみ配布していました。
renderer npm パッケージは `0.2.1` でロックステップに編入されました
（[CHANGELOG](https://github.com/alphaelements/aelm/blob/main/web/renderer/CHANGELOG.md) 参照）。

## ファイルヘッダー (`# aelm-version:`)

すべての `.aelm` / `.alib` ファイルは、自分が書かれた AELM ツール
チェーンのリリースをファイル先頭のコメントで宣言します：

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

ヘッダーの 3 つの役割：

1. **古いツールチェーンが新しいリリース向けのファイルを拒否する**
   （その toolchain がパースできない機能が含まれる可能性があるため）。
2. **新しいツールチェーンは古いリリース向けのファイルを今後も
   パース可能** — 毎リリースビルドで
   [`tests/conformance/baseline-0.2.1/`](https://github.com/alphaelements/aelm/tree/main/tests/conformance/baseline-0.2.1)
   のコンフォーマンスコーパスを通すことで保証されます。
3. **wiki の [Feature Versions](ja-Feature-Versions) カタログ** が
   *機能* → *導入バージョン* をマップするため、v0.3.0 で追加予定の
   lefthook ゲート（BD-Versioning §3.4 phase 2）が「0.3.0 で導入された
   機能を使うファイルは `# aelm-version: 0.3.0` 以降を宣言している」
   ことを検証できます。

レガシー `.aelm` / `.alib` にヘッダーを後付けするには
`aelm migrate <file>` を実行します。診断コードは `E_VERSION_001`
（ヘッダー欠落 — 0.2.x では Warning、0.3.0 から Error）と
`E_VERSION_002`（未対応 / フォーマット不正 — 常に Error）。

## Stdlib (ビルトインシンボル) バージョン

**stdlib** 列は 38 個のビルトインシンボル（`Resistor`, `Capacitor`,
`OpAmp` 等）のバージョン。ピン配置・寸法・電気特性のデフォルトは
リリースごとにスナップショット検証されます。ビルトインに変更が
入った場合は major / minor bump と
[`crates/aelm-symbol`](https://github.com/alphaelements/aelm/tree/main/crates/aelm-symbol)
の CHANGELOG エントリが必須です。

## クロスバージョン互換性ルール

- renderer `0.x.y` と VSCode 拡張 `0.x.y` は同じ `MAJOR.MINOR` で
  バイナリ互換です。patch は自由に組み合わせ可能。
- `# aelm-version: 0.2.1` を宣言した `.aelm` ファイルはすべての
  `0.2.x` ツールチェーンでパース可能です。
  [`tests/conformance/baseline-0.2.1/`](https://github.com/alphaelements/aelm/tree/main/tests/conformance/baseline-0.2.1)
  のコンフォーマンスコーパスを毎リリース実行することで保証されます。
- 公開 Rust crate (`aelm-ir`, `aelm-parser`, `aelm-symbol`, `aelm-render`,
  `aelm-wasm`) の public API は push ごとに `cargo-semver-checks` で
  検証されるため、major でないリリースで下流 Rust consumer が
  サイレントに壊れることはありません。

## リリース手順

`scripts/release.sh <patch|minor|major>` がバージョン進行の唯一の
正規ルートです：

1. 4 つの manifest が現バージョンで一致していることを検証
2. `Cargo.toml`・`vscode-extension/package.json`・
   `web/renderer/package.json` を一括 bump
3. lockfile を更新
4. `chore(release): v<new>` でコミット、`v<new>` でタグ付け

GitLab tag pipeline では：

- `verify-tag-matches-version` — 3 つの manifest が tag と一致するか
  再検証
- `release-github` — `.vsix` を GitHub release にアップロード
- `publish-marketplace` — `.vsix` を VS Code Marketplace に発行

`@alphaelements/aelm-renderer` の npm publish は現在 maintainer 操作
（`npm login` の 2FA が必要）。publish token が CI に登録され次第、
この手順も CI へ移行予定です。

## リリース別 CHANGELOG

- ツールチェーン root: [`CHANGELOG.md`](https://github.com/alphaelements/aelm/blob/main/CHANGELOG.md)
- VSCode 拡張: [`vscode-extension/CHANGELOG.md`](https://github.com/alphaelements/aelm/blob/main/vscode-extension/CHANGELOG.md)
- Renderer npm パッケージ: [`web/renderer/CHANGELOG.md`](https://github.com/alphaelements/aelm/blob/main/web/renderer/CHANGELOG.md)
