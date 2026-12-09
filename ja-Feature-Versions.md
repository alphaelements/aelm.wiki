# 機能バージョンカタログ

このページは [互換性マトリクス](ja-Compatibility) を補完する **機能 →
バージョンのカタログ**です。AELM の各公開機能を、それが導入された
toolchain リリース（および該当する場合は廃止予告 / 削除されたリリース）
にマップします。

## なぜこのカタログがあるのか

`.aelm` / `.alib` ファイルは `# aelm-version: <semver>` ヘッダーで
「自分が書かれた toolchain リリース」を宣言します。ヘッダーだけでは
ただのラベルです。**「このファイルはブロック図を使っているから
0.1.5 以上が必要、なのに 0.1.0 を宣言している → ヘッダーを上げて」**
という *互換性チェック* に変えるためには、toolchain が「どの機能が
いつ導入されたか」を知っている必要があります。それを記録するのが
このカタログです。

## どう使われるのか

* **現状 (v0.2.x)**: このカタログはドキュメントのみ。
  `# aelm-version:` ヘッダー自体は強制されています（v0.2.x では
  Warning、v0.3.0 で Error 昇格予定）が、その値とファイルが実際に
  使う機能との突合は行われていません。
* **v0.3.0 (予定、BD-Versioning §3.4 Phase 2)**: parser が各
  ファイルから `FeatureSet` をエクスポートし、lefthook pre-push が
  「ファイルの宣言バージョン ≥ FeatureSet 内の各機能の導入バージョン
  の max」を検証。違反時は CLI 診断が `error: this file uses block
  diagrams (introduced in 0.1.5) but declares aelm-version 0.1.0 —
  bump the header or remove the feature.` のように 1 行で修正方法を
  示します。

## カタログ

列の意味：

| 列 | 意味 |
|---|---|
| **Feature** | ユーザー視認の AELM 構文 / 機能 / ビルトイン名 |
| **Introduced** | その機能が利用可能になった最初の toolchain リリース |
| **Deprecated** | 廃止予告がついたリリース（warning を出す） |
| **Removed** | 削除されたリリース（パース失敗） |
| **Notes** | 仕様書 / wiki セクションへの参照 |

### 言語構文

| Feature | Introduced | Deprecated | Removed | Notes |
|---|---|---|---|---|
| `module { instances {} connections {} }` (回路図コア構文) | `0.1.0` | — | — | [DSL モジュール定義](ja-DSL-Module-Definition) |
| `part { pins {} symbol: … }` (部品定義) | `0.1.0` | — | — | [DSL 部品定義](ja-DSL-Part-Definition) |
| `use "<path>"` import 文 | `0.1.0` | — | — | [DSL 接続](ja-DSL-Connections) |
| `module Hierarchy { instances { Sub: SubModule } }` (階層インスタンス化) | `0.1.0` | — | — | [階層](ja-DSL-Module-Definition) |
| `library { name: … aelm_version: … }` メタデータヘッダー | `0.1.0` | — | — | [ライブラリ配布ガイド](ja-Library-Publishing-Guide) |
| ブロック図プリミティブ (`block`, `flow_node`, ステレオタイプ) | `0.2.0` | — | — | [ブロック図・フロー図](ja-DSL-Block-Diagram) |
| `bundles {}` ブロック（バンドルポートと `==` 接続） | `0.2.0` | — | — | [ポートバンドル](ja-DSL-Port-Bundle) |
| マルチユニット IC (`ic(left, right)` + per-unit override) | `0.2.0` | — | — | [DSL モジュール定義](ja-DSL-Module-Definition) |
| インライン `style {}` ブロック | `0.2.0` | — | — | [スタイルリファレンス](ja-Style-Reference) |
| `# aelm-version: <semver>` ファイルヘッダー | `0.2.1` | — | — | [互換性マトリクス](ja-Compatibility) |
| コネクタピンオーバーライド（インスタンス単位 `pins: { canonical: alias }`） | `0.3.1` | — | — | [DSL モジュール定義](ja-DSL-Module-Definition) |
| インスタンス単位 `show_pin_labels: bool` | `0.3.1` | — | — | [DSL モジュール定義](ja-DSL-Module-Definition) |
| ネットタップ（`<id>: net <NetName>`）と `nets { N: type { symbol: ... } }` | `0.3.1` | — | — | [DSL Connections — ネットタップ](ja-DSL-Connections) |
| プロットブロック（`plots {}` — 関数/CSV/サンプルトレース） | `0.4.0` | — | — | [DSL Plot](ja-DSL-Plot) |
| ネットタップ ごとのシンボル上書き（`G2: net GND { symbol: gnd_triangle }`） | `0.4.2` | — | — | [DSL Connections — タップごとのシンボル上書き](ja-DSL-Connections) |
| ネット `label_only: true`（旗グリフなしのテキストラベル） | `0.4.2` | — | — | [DSL Connections — ラベルのみネット](ja-DSL-Connections) |
| ネットタップ `label_offset: (dx, dy)`（ラベル位置オフセット + インタラクティブドラッグ） | `0.4.2` | — | — | [DSL Connections — ラベル位置オフセット](ja-DSL-Connections) |
| ベアネット参照の最近傍タップルーティング（`-> GND` が最寄りタップに解決） | `0.4.2` | — | — | [DSL Connections — 書き方のコツ](ja-DSL-Connections) |
| 旧来フラグインスタンスの自動マイグレーション（`GND1: GND` → ネットタップ） | `0.4.2` | — | — | [DSL Connections — 書き方のコツ](ja-DSL-Connections) |
| アノテーション `figures {}` ブロック（line / rect / circle 等） | `0.4.2` | — | — | [DSL Figure](ja-DSL-Figure) |
| パラメトリック曲線フィギュア（`figures {}` 内の `parametric`） | `0.4.2` | — | — | [DSL Figure — Parametric](ja-DSL-Figure#parametric) |
| パターン / ミラーフィギュア（`figures {}` 内の `pattern` / `mirror`） | `0.4.2` | — | — | [DSL Figure — Pattern & Mirror](ja-DSL-Figure#pattern--mirror) |
| Calc ブロック（`calcs {}` の `var` / `formula` エントリ、対話的計算） | `0.5.0` | — | — | [DSL Calc](ja-DSL-Calc) |
| ネットタップ自動バインド（ネットタップの `bind` / `bind(radius: N)` キーワード） | `0.7.0` | — | — | [DSL Connections — ネットタップ](ja-DSL-Connections#ネットタップ--電源gnd記号の共有) |
| フィールド表示オーバーライド（`fields { <field_id>: { visible: ..., offset: ..., ... } }`） | `0.7.0` | — | — | [DSL Fields](ja-DSL-Fields) |
| タイミングブロック（`timing {}` の `timing_chart` によるデジタル波形図） | `0.7.0` | — | — | [DSL Timing](ja-DSL-Timing) |

プロットブロックには複数のサブ機能が含まれ、すべて `0.4.0` で導入: [samples raw 形式](ja-DSL-Plot#インラインサンプル)（bare `x, y` 行）、[外部 `.astyle` カスケード](ja-Style-Reference#plot)（`plot { ... }` 擬似要素）、[キャンバスインタラクティブ](ja-DSL-Plot#インタラクティブ操作)（ドラッグ + ロック）。

### ビルトインシンボル

38 個のビルトインシンボルテンプレートはすべて `0.2.0` 時点で揃って
います。今後追加・削除があればここに行を増やします。

（英語版 [en-Feature-Versions](en-Feature-Versions) のテーブルを
参照。日本語訳は v0.3.0 までに揃えます。）

### CLI サブコマンド

| Subcommand | Introduced | Notes |
|---|---|---|
| `aelm export-svg` | `0.1.0` | `0.2.1` 以降は `aelm render --format svg` のエイリアス |
| `aelm export-png` | `0.1.0` | `0.2.1` 以降は `aelm render --format png` のエイリアス |
| `aelm check` | `0.1.0` | パース + DRC |
| `aelm fmt` | `0.1.0` | `.aelm` ソース整形 |
| `aelm parse` | `0.1.0` | JSON パース結果ダンプ |
| `aelm layout` | `0.1.0` | JSON レイアウト結果ダンプ |
| `aelm apply-*` | `0.2.0` | リバース sync 系（move / lock / rotate / mirror / wire-reconnect / add-connection / update-waypoints / delete-connection） |
| `aelm lib validate` / `lib compile` | `0.2.0` | ライブラリオーサリングツール |
| `aelm render` (統一バックエンド、`--format svg/png`、`--embed-font`) | `0.2.1` | [BD-Render-Backend](BD-Render-Backend.md) |
| `aelm migrate` | `0.2.1` | `# aelm-version: <semver>` ヘッダー追加 |

## カタログの更新方法

機能を追加・廃止予告・削除する際は：

1. 上記表に該当 `Introduced` / `Deprecated` / `Removed` リリースで
   行を追加 / 更新する。
2. 同じ変更を [`en-Feature-Versions`](en-Feature-Versions) にも反映。
3. 削除の場合、その機能を使っている `.aelm` ファイルの
   `# aelm-version:` は削除より前のリリースを宣言すること。

Stage 2 (v0.3.0) で機械化されます: parser が各ファイルから
`FeatureSet` を抽出し、lefthook ゲートが「ファイル宣言バージョン < 使
用機能の導入バージョン」のときに push を拒否します。それまでは
このカタログが人手で維持する真実の情報源です。
