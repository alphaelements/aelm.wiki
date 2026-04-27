# 互換性マトリクス

Aelm は **一つに揃ったツールチェーン**として配布されます。Cargo
workspace・VSCode 拡張・`aelm` CLI・`@alphaelements/aelm-renderer` npm
パッケージは同じ **MAJOR.MINOR.PATCH** バージョンを共有します — 1 つの
タグ `v<semver>` から 4 つの成果物が同じソースツリーで生成されます。

インストールした成果物の行を見れば、対応するほかのコンポーネントの
バージョンが分かります。

## ツールチェーンマトリクス

| Aelm release | VSCode Extension | `@alphaelements/aelm-renderer` (npm) | `aelm` CLI | DSL Syntax | stdlib |
|---|---|---|---|---|---|
| **`0.2.1`** (現行) | `0.2.1` | `0.2.1` (初回ロックステップリリース) | `0.2.1` | `v1` | `v1` (38 ビルトイン) |
| `0.2.0` | `0.2.0` | 未公開 | `0.2.0` | `v1` | `v1` |
| `0.1.x` | `0.1.x` | 未公開 | `0.1.x` | `v1` | `v1` |

`0.2.1` 以前のリリースは VSCode 拡張と CLI のみ配布していました。
renderer npm パッケージは `0.2.1` でロックステップに編入されました
（[CHANGELOG](https://github.com/alphaelements/aelm/blob/main/web/renderer/CHANGELOG.md) 参照）。

## DSL 構文バージョン

**DSL Syntax** 列は `.aelm` / `.alib` ファイルの構文バージョンを指します。
ファイル先頭にヘッダーで宣言します：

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

| Syntax version | 導入 | 状態 |
|---|---|---|
| `v1` | `0.2.1` | 現行 (全 `0.x.y` ツールチェーン) |

将来 `v2`, `v3`, … を追加する場合でも、過去 syntax は major リリースで
廃止予告するまでパース可能を維持します。移行ポリシーは
[DSL Syntax Versioning](ja-DSL-Syntax-Versioning) を参照。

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
- syntax `v1` の `.aelm` ファイルはすべての `0.2.x` ツールチェーンで
  パース可能です。
  [`tests/conformance/syntax-v1/`](https://github.com/alphaelements/aelm/tree/main/tests/conformance/syntax-v1)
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
