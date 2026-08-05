# DSL プロジェクト設定

> :book: [English version](en-DSL-Project-Config)

`.aproj` ファイルは AELM プロジェクト全体の設定を管理します。各プロジェクトのルートに1つの `.aproj` ファイルを配置し、グリッドレイアウト、配線動作、デフォルトの部品パラメータ、設計規則チェック（DRC）ポリシーを制御します。

## ファイル形式

`.aproj` ファイルは JSON ライクなブロック構文を使用し、トップレベルの `project` ブロック内に名前付きセクションを配置します：

```aproj
project {
    name: "MyProject"
    version: "1.0.0"
    stdlib_version: "0.1.0"
    grid { ... }
    routing { ... }
    defaults { ... }
    drc { ... }
}
```

### トップレベルフィールド

| フィールド | 型 | 必須 | 説明 |
|-----------|-----|------|------|
| `name` | 文字列 | はい | プロジェクト名。タイトルやメタデータに使用 |
| `version` | 文字列 | はい | プロジェクトバージョン（semver 推奨） |
| `stdlib_version` | 文字列 | はい | プロジェクトが依存する標準ライブラリ（`std::`）のバージョン |
| `use_embedded_stdlib` | 真偽値 | いいえ（デフォルト `true`） | `.aproj` 隣接にファイルシステム `stdlib/` が無い場合に、バイナリ同梱の stdlib を `use "stdlib/parts/..."` の解決に使用するか。`false` にすると `libraries {}` や隣接ファイルシステムの `stdlib/` での明示宣言が必須となる。#147 で追加 |

## `use` を含む場合は `.aproj` が必須 (#147)

ソースファイルに `use` 文が1つでも含まれる場合、**そのソースファイルと同一ディレクトリ** に `.aproj` を配置する必要があります。祖先ディレクトリへの walk-up は廃止されたため、上位の `.aproj` では契約を満たしません。`.aproj` が存在しない場合、CLI・LSP・VSCode 拡張が一貫して `E_PROJ_001` 診断を出力します（以前は3つのツールでどの project file が適用されるか一致していませんでした）。

組み込みシンボル（`resistor`, `transistor_npn` など）のみを使用し `use` 文を持たない回路は、従来どおり `.aproj` なしで動作します（Getting Started サンプルの UX を維持）。

## グリッド設定

`grid` ブロックは、部品の配置と整列を制御する回路図グリッドを設定します。

```aproj
grid {
    pitch_mm: 2.54
    subdivisions: 2
    visible: true
}
```

| プロパティ | 型 | デフォルト | 説明 |
|-----------|-----|-----------|------|
| `pitch_mm` | 浮動小数点 | `2.54` | グリッド間隔（mm 単位）。デフォルトの 2.54mm はスルーホール部品で標準的な 100mil（0.1 インチ）ピッチに相当 |
| `subdivisions` | 整数 | `2` | 主グリッド線間のサブグリッド分割数。値 2 でハーフピッチのサブグリッド（1.27mm）を生成 |
| `visible` | 真偽値 | `true` | 回路図エディタでグリッドを表示するかどうか |

## 配線設定

`routing` ブロックは、オートルータが部品ピン間のネットを接続する方法を制御します。AELM は3つの配線戦略をサポートし、ワイヤ接続とネットラベルの切り替えをきめ細かく制御できます。

```aproj
routing {
    mode: Auto
    max_crossings: 2
    max_distance: 15
    quality_threshold: 0.3
    power_nets: Auto
    gnd_nets: Auto
    bus_auto_detect: true
    bus_min_width: 3
    label_group_auto_detect: false
    rip_reroute_passes: 1
}
```

| プロパティ | 型 | デフォルト | 説明 |
|-----------|-----|-----------|------|
| `mode` | キーワード | `Auto` | 配線戦略：`Auto`（ルータがワイヤ/ラベルを自動判断）、`WireOnly`（常にワイヤ使用）、`LabelOnly`（常にネットラベル使用） |
| `max_crossings` | 整数 | `2` | ネットラベルに切り替える前に許容されるワイヤ交差の最大数。`Auto` モードでのみ有効 |
| `max_distance` | 整数 | `15` | ネットラベルに切り替える前のワイヤの最大距離（グリッド単位）。`Auto` モードでのみ有効 |
| `quality_threshold` | 浮動小数点 | `0.3` | 品質スコアの閾値（0.0--1.0）。このスコアを下回る配線はネットラベルで再配線される。値が低いほど寛容 |
| `power_nets` | キーワード | `Auto` | 電源ネットの描画戦略：`Auto`、`Wire`、`Label`、`Bus` |
| `gnd_nets` | キーワード | `Auto` | グランドネットの描画戦略：`Auto`、`Wire`、`Label`、`Bus` |
| `bus_auto_detect` | 真偽値 | `true` | 有効にすると、ルータが連続する信号ピンを自動的にバスにグループ化 |
| `bus_min_width` | 整数 | `3` | `bus_auto_detect` 有効時にバスを形成するのに必要な連続ピンの最小数。ラベルグループの最小メンバー数も兼ねる |
| `label_group_auto_detect` | 真偽値 | `false` | オプトイン。有効にすると、ネットラベルとして描画された同一スコープの連番ネット（例：`D0`..`D7`）を、N 本の独立したラベルではなく 1 本のトランク線＋信号ごとのタップに集約する。電源／グランドに分類されたネットは決して集約されないため、`VCC_1`/`VCC_2`/`VCC_3` のような別々のレールは個別の識別ラベルを保持する。`bus_auto_detect` とは独立した設定 |
| `rip_reroute_passes` | 整数 | `1` | 混雑解消のためのリップアップ・再配線パス数。値を大きくすると配線は整理されるが処理時間が増加 |

### 配線モードの詳細

- **Auto** -- ルータが各接続を評価し、距離・交差数・品質スコアに基づいてワイヤまたはネットラベルを選択します。ほとんどのプロジェクトで推奨されるモードです。
- **WireOnly** -- すべての接続をワイヤで描画します。複雑な回路では密集した読みにくい回路図になる可能性があります。
- **LabelOnly** -- すべての接続にネットラベルを使用します。見やすい回路図になりますが、視覚的な接続のトレーサビリティが失われます。

## デフォルト設定

`defaults` ブロックは、部品インスタンスで明示的に指定されていないパラメータのデフォルト値を設定します。

```aproj
defaults {
    footprint: "0603"
    tolerance: 5
}
```

| プロパティ | 型 | デフォルト | 説明 |
|-----------|-----|-----------|------|
| `footprint` | 文字列 | -- | デフォルトの部品パッケージ/フットプリント（例：`"0603"`、`"0805"`、`"SOT-23"`） |
| `tolerance` | 整数 | -- | 受動部品のデフォルト許容誤差（パーセント） |

## DRC 設定

`drc` ブロックは、設計規則チェックの各カテゴリを有効化/無効化します。各フラグはエラー/警告コードで識別される1つ以上の DRC ルールを制御します。

```aproj
drc {
    check_unconnected: true
    check_power: true
    check_type_mismatch: true
    check_naming: true
    check_params: true
}
```

| プロパティ | 型 | デフォルト | DRC コード | 説明 |
|-----------|-----|-----------|-----------|------|
| `check_unconnected` | 真偽値 | `true` | DRC-E001 | 未接続ピンとフローティングネットのチェック |
| `check_power` | 真偽値 | `true` | DRC-E002, DRC-E003 | 電源接続の欠落と電源ネットの競合チェック |
| `check_type_mismatch` | 真偽値 | `true` | DRC-E004, DRC-E005, DRC-E006 | ピンタイプ不一致のチェック（例：出力同士の接続、入力のフローティング） |
| `check_naming` | 真偽値 | `true` | DRC-E007, DRC-W005 | 命名規則違反と重複インスタンス名のチェック |
| `check_params` | 真偽値 | `true` | DRC-W006 | パラメータの欠落または範囲外のチェック |

### DRC コードリファレンス

| コード | 重大度 | カテゴリ | 説明 |
|--------|--------|---------|------|
| DRC-E001 | エラー | 未接続 | 未接続ピンまたはフローティングネット |
| DRC-E002 | エラー | 電源 | 電源接続の欠落 |
| DRC-E003 | エラー | 電源 | 電源ネットの競合（複数ドライバ） |
| DRC-E004 | エラー | タイプ不一致 | 出力が他の出力を駆動 |
| DRC-E005 | エラー | タイプ不一致 | 双方向ピンの競合 |
| DRC-E006 | エラー | タイプ不一致 | 入力ピンがフローティング |
| DRC-E007 | エラー | 命名 | 重複インスタンス名 |
| DRC-W005 | 警告 | 命名 | 命名規則違反 |
| DRC-W006 | 警告 | パラメータ | パラメータの欠落または範囲外 |

## ライブラリ (Issue #134)

`libraries` ブロックは、`use "..."` 文の解決時に追加で検索するディレクトリを登録します。プロジェクト外に配布される部品ライブラリを利用する主な手段です。

```aproj
libraries {
    analog_basic: { path: "./libs/analog-basic" }
    digital:      { path: "${HOME}/aelm-libs/digital" }
    vendor_xyz:   { path: "/opt/aelm/vendor/xyz" }
}
```

| フィールド | 型 | 必須 | 説明 |
|-----------|---|-----|------|
| `<name>` | 識別子 | — | ライブラリエントリのローカル識別子。現在は情報目的のみで、将来 `use <name>::...` 構文のために予約されています |
| `path` | 文字列 | はい | ライブラリディレクトリのファイルシステムパス。`~` は `$HOME` に、`${VAR}` は環境変数にそれぞれ展開されます |

パスは `.aproj` ファイルのあるディレクトリからの相対で解決されます。すなわち `./libs/analog-basic` は `<project_root>/libs/analog-basic` を指します。

### 解決の優先順位

`use "..."` のインポートパスは次の順序で検索されます。

1. `use` 文を含むファイルのあるディレクトリ (`base_dir`)
2. CLI `--library-dir` / `-L` フラグ（繰り返し可、指定順）
3. `.aproj` `libraries {}` のエントリ（宣言順）
4. `AELM_LIBRARY_PATH` 環境変数（PATH 形式、OS ネイティブ区切り文字）
5. 標準ライブラリ（`.aproj` 隣接の `stdlib/`、または隣接 `stdlib/` が無い場合は WASM 同梱版）

最初に一致したディレクトリが優先されます。`~` / `${VAR}` 展開と絶対パス正規化の後で重複していれば、最初の出現のみが採用されます。

**ユーザーライブラリは常に同梱 stdlib より優先されます。** 1〜4 のステップは stdlib（ステップ 5）より先に走り、VSCode 拡張機能の WASM 同梱 stdlib は同名ファイルが他で解決できない場合のフォールバックとしてのみ参照されます。`libraries {}` で独自の `passive.alib` を配布すれば（または ホスト側から `imports.files` マップに渡せば）、プロジェクト内のすべての `use "passive.alib"` がユーザー版に解決され、同梱版がその名前で返ることはありません。この契約は `aelm-wasm` の `test_library_paths_override_embedded_stdlib` で検証されており、サイレントに退行しないよう固定されています。

### `.alib` ファイル側のメタデータ

この仕組みを通じて配布される `.alib` ファイルは、先頭に `library {}` ヘッダを宣言できます。

```
library {
    name: "@aelm/analog-basic"
    version: "0.1.0"
    license: "MIT"
    authors: ["Alice", "Bob"]
    aelm_version: ">=0.4.2"
}

part OpAmpGeneric { ... }
```

Phase 1 ではこのメタデータは解析・保持されるのみで（`aelm parse` の JSON 出力に含まれます）、semver 互換性チェックは行いません。`aelm_version` が実行中の CLI / WASM バージョンと整合するかどうかの強制は、後続フェーズで実装します。

## 完全な例

すべてのオプションを指定した `.aproj` ファイルの完全な例：

```aproj
project {
    name: "AudioAmplifier"
    version: "2.1.0"
    stdlib_version: "0.1.0"

    libraries {
        analog_basic: { path: "./libs/analog-basic" }
        digital:      { path: "${HOME}/aelm-libs/digital" }
    }

    grid {
        pitch_mm: 2.54
        subdivisions: 2
        visible: true
    }

    routing {
        mode: Auto
        max_crossings: 2
        max_distance: 15
        quality_threshold: 0.3
        power_nets: Label
        gnd_nets: Label
        bus_auto_detect: true
        bus_min_width: 3
        rip_reroute_passes: 2
    }

    defaults {
        footprint: "0603"
        tolerance: 5
    }

    drc {
        check_unconnected: true
        check_power: true
        check_type_mismatch: true
        check_naming: true
        check_params: true
    }
}
```

この設定は「AudioAmplifier」というプロジェクトを構成し、外部ライブラリ 2 つをリゾルバに配線、標準グリッド間隔、電源・グランドネットにネットラベルを使用する自動配線、デフォルトフットプリントとして 0603、全 DRC チェックを有効にしています。
