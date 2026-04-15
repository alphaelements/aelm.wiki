# CLI リファレンス

> **[English version / 英語版](../en/CLI-Reference.md)**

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

## コマンド

### `export-svg`

回路を SVG ベクター画像としてエクスポートします。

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

## 終了コード

| コード | 意味 |
|--------|------|
| `0` | 成功 |
| `1` | エラー（パース失敗、DRC 違反、またはフォーマットチェック失敗） |

## 関連ページ

- [CLI Apply コマンド](CLI-Apply-Commands.md) — ファイルをプログラム的に変更するデバッグコマンド
- [DSL 概要](DSL-Overview.md) — Aelm DSL 構文リファレンス
- [スタイルリファレンス](Style-Reference.md) — `.astyle` スタイルシートの書式
