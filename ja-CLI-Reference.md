# CLI リファレンス

> **[English version / 英語版](en-CLI-Reference.md)**

## 概要

`aelm` は VSCode の外部で電子回路のビルド、チェック、エクスポートを行うコマンドラインツールです。パース、バリデーション、フォーマット、レンダリングなど、すべてのコア操作をスタンドアロンコマンドとして提供します。

## インストール

### ソースからビルド

```bash
git clone https://gitlab.home/apro/eda/aelm.git
cd aelm
cargo install --path crates/aelm-cli
```

### Cargo 経由

```bash
cargo install aelm
```

## グローバルフラグ

| フラグ | 説明 |
|--------|------|
| `-v` / `--verbose` | 出力の詳細度を上げる。重ね掛け可能: `-v` = Info, `-vv` = Debug, `-vvv` = Trace |
| `-L` / `--library-dir <DIR>` | `use "..."` 解決用の追加ライブラリ検索ディレクトリを登録する。繰り返し可。`base_dir` の後、`.aproj` `libraries {}` エントリおよび `AELM_LIBRARY_PATH` の前に参照される。`~` および `${VAR}` が展開される |

## 環境変数

| 変数 | 説明 |
|------|------|
| `AELM_LIBRARY_PATH` | PATH 形式の追加ライブラリ検索ディレクトリ一覧（OS ネイティブ区切り文字: Unix は `:`、Windows は `;`）。CLI `-L` と `.aproj libraries` の後に参照される。パスには `~` と `${VAR}` が使用可能 |
| `AELM_STDLIB_PATH` | 標準ライブラリの場所を上書きする |

## ライブラリパス解決

`use "..."` 文の処理時、リゾルバは以下の順序でディレクトリを検索します。最初に一致するファイルを含むディレクトリが優先されます。

1. `use` 文を含むファイルのあるディレクトリ (`base_dir`)
2. CLI `-L` / `--library-dir` エントリ（指定順）
3. `.aproj` `libraries {}` エントリ（宣言順）
4. `AELM_LIBRARY_PATH` を分割したパス（指定順）
5. 標準ライブラリ (`stdlib/`)

`.aproj` 構文と `library {}` ファイルヘッダについては [DSL プロジェクト設定](ja-DSL-Project-Config#ライブラリ-issue-134) を参照してください。

## コマンド

### `render`

統一された `Backend` trait（BD-Render-Backend §9）経由で回路をレンダリングします。`SvgBackend`（デフォルト）または `PngBackend`（`--format png`）を使うネイティブ Rust 実装で、WebView や npm `@alphaelements/aelm-renderer` パッケージと**同じ単一実装**を共有します。

```bash
aelm render input.aelm [-o output.{svg,png}] [--format svg|png] [--dpi 300] \
                        [--theme light|dark] [--background theme|none|#RRGGBB] \
                        [--margin 5.0] [--grid] [-m module_name] [-s style.astyle]
```

| フラグ | 説明 |
|--------|------|
| `input` | 入力 `.aelm` ファイル（`-` または省略で標準入力から読み込み） |
| `-o, --output` | 出力ファイルパス（デフォルト: フォーマットに応じて `<input>.{svg,png}`、標準入力時は標準出力） |
| `--format` | `svg`（デフォルト）または `png`。PNG は `PngBackend`（tiny-skia 直接ラスタライズ）経由 |
| `--dpi` | PNG の解像度 (DPI 単位、デフォルト: `300`、`--format png` のときのみ使用) |
| `--theme` | `light`（デフォルト）または `dark` |
| `--background` | `theme`（`--theme` に合わせる）、`none`（透過）、または `#RRGGBB` / `#RGB` の HEX カラー |
| `--margin` | ダイアグラムの周囲マージン（mm 単位、デフォルト: `5`） |
| `--grid` | 背景グリッドを含める（デフォルトはオフ — ファイルサイズをダイアグラム自体に比例させるため） |
| `-m, --module` | 特定のモジュールをレンダリング（デフォルト: 最初のモジュール） |
| `-s, --style` | カスタム `.astyle` スタイルシートを適用 |

`render` サブコマンドは `aelm export-svg` / `aelm export-png` / WASM `render_to_svg` / `render_to_canvas` API / `@alphaelements/aelm-renderer` と同じ `SvgBackend` / `PngBackend` 実装に到達します。出力は BD-Render-Backend §3 の explicit-attrs 契約による属性差分を除き、これらすべての経路と同等です。

### `export-svg`

回路を SVG ベクター画像としてエクスポートします。`render` と同じ `SvgBackend` エンジン — 既存シェルスクリプトとの互換性のため維持。

```bash
aelm export-svg input.aelm [-o output.svg] [--grid] [-m module_name] [-s style.astyle]
```

| フラグ | 説明 |
|--------|------|
| `input` | 入力 `.aelm` ファイル（必須） |
| `-o, --output` | 出力ファイルパス（デフォルト: 標準出力または入力ファイル名ベース） |
| `--grid` | グリッド線を出力に含める |
| `-m, --module` | 特定のモジュールをレンダリング（デフォルト: 最初のモジュール） |
| `-s, --style` | カスタム `.astyle` スタイルシートを適用 |

**`render` と `export-svg` の選び方**: `render` が新しい推奨エントリポイントです — `--theme` / `--background` / `--margin` / 標準入力を追加。`export-svg` は既存スクリプトのために維持され、引き続きサポートされます。

### `export-png`

回路を PNG ラスター画像としてエクスポートします。

```bash
aelm export-png input.aelm [-o output.png] [--dpi 300] [--grid] [-m module_name] [-s style.astyle]
```

| フラグ | 説明 |
|--------|------|
| `--dpi` | 解像度（DPI 単位、デフォルト: 300） |
| `-o, --output` | 出力ファイルパス（デフォルト: 入力ファイル名ベース） |
| `--grid` | グリッド線を出力に含める |
| `-m, --module` | 特定のモジュールをレンダリング（デフォルト: 最初のモジュール） |
| `-s, --style` | カスタム `.astyle` スタイルシートを適用 |

### `check`

パースおよび DRC バリデーションを実行します。

```bash
aelm check input.aelm
```

診断結果（エラー、警告）を標準エラー出力に出力します。終了コード: `0` = 問題なし、`1` = エラーあり。

### `fmt`

`.aelm` ソースファイルをフォーマットします。

```bash
aelm fmt input.aelm [--check]
```

| フラグ | 説明 |
|--------|------|
| `--check` | フォーマット済みかチェック（未フォーマットなら終了コード 1、ファイルは変更しない） |

`--check` なしの場合、ファイルをインプレースで整形します。

### `parse`

パース結果を JSON としてダンプします（デバッグ/検査用）。

```bash
aelm parse input.aelm
```

パースされた AST を JSON 形式で標準出力に出力します。パーサーの動作確認に便利です。

### `layout`

レイアウト結果を JSON としてダンプします（デバッグ/検査用）。

```bash
aelm layout input.aelm [-m module_name]
```

| フラグ | 説明 |
|--------|------|
| `-m, --module` | 対象モジュール（デフォルト: 最初のモジュール） |

計算済みレイアウト（コンポーネント位置、配線経路）を JSON 形式で標準出力に出力します。

## 使用例

```bash
# 回路を SVG にエクスポート
# 推奨される新しいエントリポイント
aelm render my_circuit.aelm -o my_circuit.svg

# PNG 出力 (PngBackend 経由、SVG を経由しない直接ラスタライズ)
aelm render my_circuit.aelm --format png --dpi 300 -o my_circuit.png

# ダークテーマでレンダリング
aelm render my_circuit.aelm --theme dark -o my_circuit_dark.svg

# パイプ対応: 標準入力からソースを読み、標準出力に SVG を流す
cat my_circuit.aelm | aelm render - > my_circuit.svg

# legacy export-svg (同じエンジン、フラグは少なめ)
aelm export-svg my_circuit.aelm -o my_circuit.svg

# カスタムスタイルとグリッド付きでエクスポート
aelm export-svg my_circuit.aelm -s dark_theme.astyle --grid

# 高解像度 PNG をエクスポート
aelm export-png my_circuit.aelm -o my_circuit.png --dpi 600

# エラーチェック
aelm check my_circuit.aelm

# ソースコードのフォーマット
aelm fmt my_circuit.aelm

# フォーマットチェック（ファイル変更なし）
aelm fmt my_circuit.aelm --check

# デバッグ用の詳細出力
aelm -vvv check my_circuit.aelm

# パースツリーを JSON でダンプ
aelm parse my_circuit.aelm

# 特定モジュールのレイアウトをダンプ
aelm layout my_circuit.aelm -m PowerSupply
```

### `lib validate` (#134-P3)

`.alib` ファイル 1 つまたはディレクトリをリントして配布可能品質を検査する。

```bash
aelm lib validate <path> [--strict]
```

| フラグ | 説明 |
|--------|------|
| `<path>` | `.alib` ファイル、またはディレクトリ（再帰的に検索） |
| `--strict` | メタデータ関連の警告 (L001, L002) をエラーに昇格させる |

Lint ルール:

| コード | 意味                                           | 既定の重大度 |
|--------|------------------------------------------------|--------------|
| L001   | `library {}` ヘッダが無い                      | 警告         |
| L002   | `library.name` が空                            | 警告         |
| L003   | カスタム symbol のピン位置がグリッド外         | エラー       |
| L004   | カスタム symbol 名の重複                       | エラー       |
| L005   | part 名の重複                                  | エラー       |
| L006   | 未知の symbol テンプレートを参照する part      | エラー       |

### `lib compile` (#134-P3)

SVG サブセット・AELM DrawCommand JSON・`.alib` `symbol {}` ブロック間を変換する。

```bash
aelm lib compile <src> [-o <out>] [--to-json] [--to-aelm]
```

| フラグ | 説明 |
|--------|------|
| `<src>` | 入力 `.svg` / `.alib` / `.json` |
| `-o, --output` | 出力ファイル。省略時は stdout |
| `--to-json` | AELM DrawCommand JSON へ変換 |
| `--to-aelm` | `.alib` `symbol {}` ブロックへ変換 |

受理する SVG サブセットは `<line>` / `<rect>` / `<circle>` / `<polyline>` / `<polygon>` / `<g>` と、`http://aelm.dev/ns` 名前空間の `<aelm:pin>` / `<aelm:label-anchor>` 要素。それ以外の要素が含まれると変換は中止される。

## 組み込み stdlib (#134-P3)

`aelm` バイナリは `include_dir!` により標準ライブラリを内蔵している。ファイルシステム上の stdlib が見つからない場合（`.aproj` 隣接に `stdlib/` が無い、`AELM_STDLIB_PATH` も未設定、バイナリ隣接にも無い）、初回実行時に `$TMPDIR/aelm-embedded-stdlib/` へ展開され、resolver の library paths に追加される。したがって `use "stdlib/parts/passive.alib"` はそのまま動作する。

ファイルシステム上の stdlib が存在する場合はそちらが優先されるため、stdlib を fork して差し替える従来の使い方も維持される。

## 終了コード

| コード | 意味 |
|--------|------|
| `0` | 成功 |
| `1` | エラー（パース失敗、DRC 違反、またはフォーマットチェック失敗） |

## 関連ページ

- [CLI Apply コマンド](CLI-Apply-Commands.md) — ファイルをプログラム的に変更するデバッグコマンド
- [DSL 概要](DSL-Overview.md) — AELM DSL 構文リファレンス
- [スタイルリファレンス](Style-Reference.md) — `.astyle` スタイルシートの書式
