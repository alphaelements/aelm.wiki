# CLI リファレンス

> **[English version / 英語版](en-CLI-Reference.md)**

## 概要

`aelm` は VSCode の外部で電子回路のビルド、チェック、エクスポートを行うコマンドラインツールです。パース、バリデーション、フォーマット、レンダリングなど、すべてのコア操作をスタンドアロンコマンドとして提供します。

## インストール

### ソースからビルド

```bash
git clone https://github.com/alphaelements/aelm.git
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
| `--ignore-version` | インポートしたライブラリの `library.aelm_version` 要件を満たさないときに出る `E_LIB_001` 診断を抑制する。要件自体が不正な場合 (`E_LIB_002`) は引き続き表示される |
| `--json` | 人間向けテキストの代わりに構造化 JSON を出力する。`parse` / `check` / `fmt` / `layout` / `lib validate` および全 `apply-*` コマンドが対応（`pipeline` コマンドは常に JSON を出力）。[JSON 出力と MCP 連携](#json-出力と-mcp-連携) を参照 |
| `--dry-run` | ファイルを変更せず、変更後のソースを標準出力に書き出す。`apply-*` と `fmt` で有効。他のコマンドでは無視される |

## JSON 出力と MCP 連携

CLI は一時ファイルや stderr のスクレイピングなしで自動エージェント（MCP サーバーなど）から駆動できるよう設計されています。これを支える 2 つの仕組みがあります。

- **`--stdin`** — `parse` / `check` / `fmt` / `layout` はファイルパスの代わりに標準入力からソースを読み込みます。（`render` は同じ目的で `-` センチネルまたは位置引数の省略を使います。）
- **`--json`** — 対応する各コマンドは結果を単一の統一エンベロープでラップします。

```json
{
  "success": true,
  "data": { "...コマンド固有..." },
  "diagnostics": [
    {
      "code": "DRC-E001",
      "severity": "error",
      "message": "Unconnected pin: R1.p2",
      "span": { "line": 15, "column": 5, "length": 5 }
    }
  ]
}
```

- `success` は `error` 重大度の診断が 1 つでもあると `false` になります。
- `data` は `null`／省略、またはコマンド固有の内容です（各コマンドの説明を参照）。
- `diagnostics[].span` は `line` / `column`（いずれも 1 始まり）と `length`（バイト数）を使います。

JSON は常に **標準出力** へ、（`--json` を使わない場合の）人間向け診断は **標準エラー出力** へ流れます。この分離により、コンシューマは標準出力を無条件に JSON としてパースできます。終了コードは従来通りで、JSON エンベロープを出力した後でもエラーがあれば非ゼロで終了します。

## 環境変数

| 変数 | 説明 |
|------|------|
| `AELM_LIBRARY_PATH` | PATH 形式の追加ライブラリ検索ディレクトリ一覧（OS ネイティブ区切り文字: Unix は `:`、Windows は `;`）。CLI `-L` と `.aproj libraries` の後に参照される。パスには `~` と `${VAR}` が使用可能 |
| `AELM_STDLIB_PATH` | 標準ライブラリの場所を上書きする |
| `AELM_TYPST_BIN` | `aelm doc build` / `doc export` が使う外部 Typst CLI（`--typst-bin` が優先） |
| `AELM_FONT_PATHS` | `aelm doc` の追加フォントディレクトリ（`:` 区切り。`--font-path` とマージされる） |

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
aelm check --stdin            # 標準入力からソースを読む
aelm check input.aelm --json  # 構造化出力
```

| フラグ | 説明 |
|--------|------|
| `input` | 入力 `.aelm` ファイル（`--stdin` 使用時は省略） |
| `--stdin` | ファイルの代わりに標準入力からソースを読む |
| `--json` | JSON エンベロープを出力。`data.summary` = `{ error_count, warning_count }`、すべてのパース／DRC／feature-version 診断は `diagnostics[]` に入る |
| `--strict-feature-version` | 「ヘッダが使用機能より古い」警告をエラーに昇格させる |

`--json` なしでは診断は標準エラー出力へ。終了コード: `0` = 問題なし（または警告のみ）、非ゼロ = エラーあり。`--json` 付きでもエンベロープを標準出力に出した上で終了コードはエラーを反映します。

### `fmt`

`.aelm` ソースファイルをフォーマットします。

```bash
aelm fmt input.aelm                 # インプレース（デフォルト）
aelm fmt input.aelm --check         # 検査のみ
cat input.aelm | aelm fmt --stdin   # パイプ → 標準出力
aelm fmt input.aelm -o -            # 標準出力へ整形、ファイルは変更しない
aelm fmt input.aelm --json          # { formatted, changed }
```

| フラグ | 説明 |
|--------|------|
| `input` | 入力 `.aelm` ファイル（`--stdin` 使用時は省略） |
| `--stdin` | 標準入力からソースを読み、整形結果を標準出力に書く |
| `--check` | フォーマット済みかチェック（未フォーマットなら終了コード 1、ファイルは変更しない） |
| `-o, --output` | 出力ファイル。`-` を指定すると入力を変更せず標準出力に書く |
| `--json` | `data.formatted`（整形後ソース）と `data.changed`（差分があったか）を持つ JSON エンベロープを出力 |

`--check` / `--stdin` / `-o -` / `--json` のいずれも無い場合、`fmt` はファイルをインプレースで整形します（従来動作のまま）。

### `parse`

パース結果を JSON としてダンプします（デバッグ/検査用）。

```bash
aelm parse input.aelm
aelm parse --stdin
aelm parse input.aelm --json   # 統一エンベロープでラップ
```

| フラグ | 説明 |
|--------|------|
| `input` | 入力 `.aelm` ファイル（`--stdin` 使用時は省略） |
| `--stdin` | ファイルの代わりに標準入力からソースを読む |
| `--json` | パース結果（`parts`、`modules`、`bundles`、`library`）を統一 `{ success, data, diagnostics }` エンベロープでラップ。`--json` なしでは従来通り生の JSON オブジェクトを出力 |

### `layout`

レイアウト結果を JSON としてダンプします（デバッグ/検査用）。

```bash
aelm layout input.aelm [-m module_name]
aelm layout --stdin
aelm layout input.aelm --json
```

| フラグ | 説明 |
|--------|------|
| `input` | 入力 `.aelm` ファイル（`--stdin` 使用時は省略） |
| `--stdin` | ファイルの代わりに標準入力からソースを読む |
| `-m, --module` | 対象モジュール（デフォルト: 最初のモジュール） |
| `--json` | レイアウト結果（`layout`、`routing`、`diagnostics`）を統一エンベロープでラップ |

計算済みレイアウト（コンポーネント位置、配線経路）を JSON 形式で標準出力に出力します。

### `pipeline`

複数のパイプラインステージを 1 プロセスで実行します。パース結果をステージ間で共有するため、`parse` / `check` / `render` を個別に呼ぶより大幅に高速です。出力は **常に** 統一 JSON エンベロープです。

```bash
aelm pipeline input.aelm --stages parse,check
cat input.aelm | aelm pipeline --stdin --stages parse,check,render
aelm pipeline input.aelm --stages render --render-format png --dpi 150
```

| フラグ | 説明 |
|--------|------|
| `input` | 入力 `.aelm` ファイル（`--stdin` 使用時は省略） |
| `--stdin` | ファイルの代わりに標準入力からソースを読む |
| `--stages` | カンマ区切りのステージ: `parse`、`check`、`render`（デフォルト: `parse,check`） |
| `--render-format` | render ステージの形式: `svg`（デフォルト）または `png` |
| `--dpi` | render ステージの PNG 解像度（デフォルト: `300`） |
| `--theme` | render ステージのテーマ: `light`（デフォルト）または `dark` |
| `-m, --module` | レンダリング／レイアウト対象モジュール |
| `-s, --style` | render ステージの `.astyle` スタイルシート |

`data` には要求した各ステージのキーが入ります。

- `parse` → `{ module_count, part_count, modules, parts }`
- `check` → `{ summary: { error_count, warning_count } }`
- `render` → `{ format, image_base64, width_px, height_px }`。SVG の場合 `image_base64` は生の SVG XML を、PNG の場合は標準の base64 エンコード済み PNG バイト列を保持します。

```json
{
  "success": true,
  "data": {
    "parse": { "module_count": 1, "part_count": 1, "modules": [], "parts": [] },
    "check": { "summary": { "error_count": 0, "warning_count": 1 } },
    "render": { "format": "svg", "image_base64": "<svg ...>", "width_px": 466, "height_px": 226 }
  },
  "diagnostics": []
}
```

### `parts`

標準ライブラリおよびユーザーライブラリのパーツカタログを閲覧する。ライブラリファイルを開かずに利用可能な部品を探すのに便利。

```bash
aelm parts list                              # 全パーツ（人間向け）
aelm parts list --category passive --json    # カテゴリで絞り込み
aelm parts info Resistor --json              # パーツ詳細
aelm parts info Resistor --render-symbol --json   # シンボル SVG を埋め込む
aelm parts search "cap" --limit 5 --json     # ファジー検索
aelm parts info MyPart --from ./vendor.alib  # 特定の .alib から読み込む
```

| サブコマンド | 説明 |
|------------|-------------|
| `list [--category C]` | 全パーツ一覧（stdlib + `-L` ライブラリ） |
| `info <name> [--render-symbol] [--from FILE]` | ピン・パラメータ・フットプリント・メタデータ・ソースを表示 |
| `search <query> [--limit N]` | 名前・説明・カテゴリ・MPN をファジー検索 |

各 JSON 結果には `source`（`stdlib` / `user`）と `source_file` が含まれる。`--render-symbol` はパーツのシンボルをインライン SVG 文字列として `symbol_svg` に埋め込む。

### `symbols`

シンボルテンプレートを列挙・レンダリングする。組み込みテンプレートと、スキャンしたライブラリ内のユーザー定義 `symbol {}` ブロックの両方が対象。

```bash
aelm symbols list --json                     # 組み込み + カスタム全て
aelm symbols list --category passive         # カテゴリで絞り込み
aelm symbols list --scan-project             # 隣接する .aproj のライブラリも含める
aelm symbols info resistor --json            # ピン・bbox・描画コマンド・SVG
aelm symbols info ic --params left=4 right=4 --json   # パラメトリックシンボル
aelm symbols render resistor -o resistor.svg # ファイルへ出力（または stdout）
```

| サブコマンド | 説明 |
|------------|-------------|
| `list [--category C] [--scan-project]` | 組み込み + カスタムシンボルをカテゴリ別に一覧 |
| `info <name> [--params K=V,...] [--from FILE]` | ピン・バウンディングボックス・描画コマンド数・レンダリング SVG |
| `render <name> [-o FILE] [--params K=V,...]` | テンプレートを単体 SVG にレンダリング |

パラメトリックシンボル（`ic` / `connector`）は `--params left=4 right=4` を受け付ける。`-o` を省略すると `render` は SVG を stdout に出力する。

### `examples`

ツールチェーンに同梱されたサンプル回路を閲覧する。

```bash
aelm examples list --json                    # 説明付きカタログ
aelm examples list --category flow           # カテゴリで絞り込み
aelm examples get hello --json               # ソーステキスト
aelm examples get hello --render --json      # ソース + レンダリング SVG
```

| サブコマンド | 説明 |
|------------|-------------|
| `list [--category C]` | サンプル一覧（カテゴリ: `circuit`, `block`, `flow`, `gallery`, `math`, `calc`, `plot`, `figure`, `note`, `demo`） |
| `get <name> [--render]` | ソースを返す。`--render` で `svg` に SVG を追加 |

### `export-drilldown`

階層ブロック図をモジュール階層ごとのSVGに出力し、モジュール参照ブロックから下位階層のファイルへリンクを張ります。

```bash
aelm export-drilldown input.aelm --out-dir out/ [-m root_module] [-s style.astyle] [--json]
```

| フラグ | 説明 |
|--------|------|
| `input` | 最上位の `.aelm` ファイル |
| `--out-dir` | 出力ディレクトリ（なければ作成） |
| `-m, --module` | ルートモジュール（既定はファイルの最上位モジュール） |
| `-s, --style` | 全階層に `.astyle` スタイルシートを適用 |

ルートと、モジュール参照でたどれる全モジュールについて `<Module>.svg` を出力します。深度上限は 16 固定（ルートが深さ1）で、深度オプションはなく `--max-depth` は拒否されます。参照先不明（`E_DDN_001`）・循環（`E_DDN_002`）・深さ16超（`E_DDN_003`）は標準エラーに警告として出力され、残りの階層は出力され、該当ブロックにはリンクが付きません。`--json` 指定時は標準出力に `{ success, data: { input, out_dir, root, files, levels[] }, diagnostics }` を返します。[[ja-DSL-Block-Diagram]] §2.12 も参照してください。

### `doc`

埋め込み回路を含む Markdown を PDF（`doc build`）、または Typst ソースと SVG（`doc export`）に変換します。`![alt](file.aelm)` と `![alt](file.aproj)` の参照は SVG に描画されて埋め込まれます。

```bash
aelm doc build input.md [-o out.pdf] [-t template] [--out-dir dir] [--no-cache] [--json]
aelm doc export input.md [-t template] [--out-dir dir] [--no-cache] [--json]
```

どちらのサブコマンドも、コンパイラとフォントのオプションを受け付けます。

| フラグ | 説明 |
|--------|------|
| `--typst-bin <PATH>` | 内蔵コンパイラの代わりに外部 Typst CLI（0.12.0 以上）でコンパイルする。`AELM_TYPST_BIN` より優先 |
| `--font-path <DIR>` | 追加フォントディレクトリ（複数指定可。`AELM_FONT_PATHS` とマージ） |
| `--no-bundled-cjk-fonts` | 同梱の Noto Sans JP を使わない（欧文・数式フォントは維持） |

フロントマターの `font`（`font_sans` の別名）・`font_sans`・`font_serif` で本文フォントを指定できます。Noto Sans JP のサブセットを同梱しているため、フォント未インストールでも日本語が描画されます。

| コード | 意味 |
|--------|------|
| `E_DOC_008` | PDF ビルドに使える Typst コンパイラがない |
| `W_DOC_004` | 外部 Typst CLI が 0.12.0 未満、または実行できない。内蔵コンパイラを使用 |
| `W_DOC_005` | 指定したフォントディレクトリが存在しない／読めない。スキップされる |
| `W_DOC_006` | フロントマター指定のフォントが未インストール、または日本語対応フォントがない |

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

# --- MCP / スクリプト向け ---

# パイプから検証、構造化出力
cat my_circuit.aelm | aelm check --stdin --json

# バッファをディスクに書かずに整形
cat my_circuit.aelm | aelm fmt --stdin

# ファイルを変更せず配置編集をプレビュー
aelm apply-move my_circuit.aelm R1 5.08 10.16 --dry-run

# 編集結果を構造化ソース＋差分として取得
aelm apply-move my_circuit.aelm R1 5.08 10.16 --json

# parse + check + render を 1 プロセスで実行
cat my_circuit.aelm | aelm pipeline --stdin --stages parse,check,render
```

### `lib validate`

`.alib` ファイル 1 つまたはディレクトリをリントして配布可能品質を検査する。

```bash
aelm lib validate <path> [--strict] [--json]
```

| フラグ | 説明 |
|--------|------|
| `<path>` | `.alib` ファイル、またはディレクトリ（再帰的に検索） |
| `--strict` | メタデータ関連の警告 (L001, L002) をエラーに昇格させる |
| `--json` | JSON エンベロープを出力。`data` = `{ files_checked, error_count, warning_count, findings[] }`、各 finding は `{ file, code, severity, message }` |

Lint ルール:

| コード | 意味                                           | 既定の重大度 |
|--------|------------------------------------------------|--------------|
| L001   | `library {}` ヘッダが無い                      | 警告         |
| L002   | `library.name` が空                            | 警告         |
| L003   | カスタム symbol のピン位置がグリッド外         | エラー       |
| L004   | カスタム symbol 名の重複                       | エラー       |
| L005   | part 名の重複                                  | エラー       |
| L006   | 未知の symbol テンプレートを参照する part      | エラー       |

### `lib compile`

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

## 組み込み stdlib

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
