> 📖 [English version](en-DSL-Part-Definition)

# DSL 部品定義

## 1. 概要

**part** は再利用可能なコンポーネントテンプレートを定義します。抵抗、トランジスタ、ICなどの電子部品の設計図にあたります。オブジェクト指向プログラミングにおけるクラスと同様に、partを一度定義すれば、`module` ブロック内で複数の**インスタンス**を作成できます。

```
// テンプレート定義
part Resistor { ... }

// インスタンス作成（モジュール内）
module MyCircuit {
    instances {
        R1: Resistor(value: 10k)
        R2: Resistor(value: 4.7k)
    }
}
```

各インスタンスは固有のリファレンスデジグネータ（R1, R2, ...）を持ちますが、ピンレイアウト、シンボル、フットプリントはpartテンプレートで定義されたものを共有します。

## 1a. ファイル先頭の `library {}` ヘッダ (Issue #134)

ライブラリとして配布される `.alib`（または `.aelm`）ファイルは、先頭に（`use` / `part` / `module` より前に）ファイル自身に関するメタデータを宣言できます。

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

| フィールド | 型 | 必須 | 説明 |
|-----------|---|-----|------|
| `name` | 文字列 | はい | ライブラリ識別子（例: `"@aelm/analog-basic"`）。Phase 1 では情報目的のみ |
| `version` | 文字列 | いいえ | ライブラリの semver バージョン |
| `license` | 文字列 | いいえ | SPDX 形式のライセンス識別子 |
| `authors` | 文字列配列 | いいえ | 自由形式の著者リスト。空配列も許容されます |
| `aelm_version` | 文字列 | いいえ | AELM ツールチェーンへの semver 要求。解析・保持され、強制は後続フェーズで実装予定 |

ヘッダはオプションで、存在しないファイルも後方互換です。ライブラリの登録方法については [DSL プロジェクト設定 §ライブラリ](ja-DSL-Project-Config#ライブラリ-issue-134) も参照してください。

## 2. 基本構文

最小限の有効なpartには、少なくとも1つのピンとシンボル参照が必要です。

```
part Resistor {
    params {
        value: Ohm = 10k
    }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: resistor
}
```

partブロックは6つのサブブロックをサポートしています。

| サブブロック   | 必須 | 用途                               |
|---------------|------|-----------------------------------|
| `params`      | いいえ | コンポーネント値のパラメータ化     |
| `pins`        | はい  | 電気的接続ポイントの定義           |
| `symbol`      | はい  | 回路図シンボルテンプレートの選択   |
| `footprints`  | いいえ | PCBフットプリントパッケージの指定  |
| `metadata`    | いいえ | 説明情報の付加                     |
| `units`       | いいえ | マルチユニットICのサブユニット定義 |

## 3. パラメータブロック

`params` ブロックは、型、単位、オプションのデフォルト値を持つ名前付きパラメータを宣言します。パラメータにより、インスタンス作成時に部品の値をカスタマイズできます。

### 構文

```
param_name: Type = default_value
```

### パラメータの型

#### SI単位型

| 型       | 単位    | 値の例                  |
|----------|---------|------------------------|
| `Ohm`    | オーム  | `10k`, `4.7M`, `100`  |
| `Farad`  | ファラド | `100n`, `10u`, `1p`   |
| `Henry`  | ヘンリー | `10u`, `100n`          |
| `Hertz`  | ヘルツ  | `16M`, `32.768k`       |
| `Volt`   | ボルト  | `3.3`, `5`, `12`       |
| `Ampere` | アンペア | `500m`, `2`            |
| `Watt`   | ワット  | `0.125`, `1`           |

SI接頭辞表記をサポートしています: `p`（ピコ）、`n`（ナノ）、`u`（マイクロ）、`m`（ミリ）、`k`（キロ）、`M`（メガ）、`G`（ギガ）。

#### 無次元型

| 型        | 説明              | 値の例                   |
|-----------|-------------------|-------------------------|
| `Float`   | 浮動小数点数      | `3.14`, `0.5`           |
| `Percent` | パーセント値      | `1`, `5`, `10`          |
| `Length`  | 物理的長さ        | `2.54`                  |
| `Integer` | 整数値            | `8`, `16`, `32`         |
| `String`  | テキスト文字列    | `"NPN"`, `"SOT-23"`     |

### 例

```
part Resistor {
    params {
        value: Ohm = 10k
        tolerance: Percent = 1
        power_rating: Watt = 0.125
    }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: resistor
}
```

インスタンス作成時、デフォルト値のないパラメータは必ず指定する必要があります。デフォルト値のあるパラメータは上書きできます。

```
R1: Resistor(value: 4.7k, tolerance: 5)
```

## 4. ピンブロック

`pins` ブロックは、コンポーネントのすべての電気的接続ポイントを定義します。各ピン宣言では、ピン名、電気型、パッド番号、オプションのサイドヒントを指定します。

### 構文

```
pin_name: electrical_type @pad_number [side: left|right|top|bottom]
```

- **`pin_name`** -- ピンの識別子。`snake_case` または `UPPER` の命名規則を使用します。
- **`electrical_type`** -- DRC動作を制御する8つの型のいずれか（下記参照）。
- **`@pad_number`** -- 論理ピンをフットプリント上の物理パッドにマッピングします。
- **`side`** -- シンボルレンダリング時の配置に関するオプションのヒント。

### 電気型

AELMは8つの電気型を定義しています。各型はDRC（設計ルールチェック）エンジンで使用される意味的情報を持ちます。

#### `input` -- 信号入力

入力ピンは、正確に1つの出力または双方向ソースによって駆動される必要があります。DRCは未接続の入力をエラーとしてフラグします。フローティング入力はほぼ常に設計ミスだからです。

```
non_inv: input @3 [side: left]
```

#### `output` -- 信号出力

出力ピンはネット上に信号を駆動します。DRCは同じネットに複数の出力が接続されること（バスコンテンション）を防止します。1つの出力で複数の入力を駆動できます。

```
out: output @1 [side: right]
```

#### `passive` -- パッシブ素子

パッシブピンには固有の方向性がありません。抵抗のリード、コンデンサのプレート、インダクタの端子など、2端子デバイスに使用されます。DRCはネット上の任意の数のパッシブピンを許可します。

```
p1: passive @1
p2: passive @2
```

#### `power` -- 電源供給

電源ピンは電源レール（VCC、3V3、5Vなど）に接続します。DRCは電源ピンが適切な電源ネットに接続されていることを確認し、異なる電源ドメイン間の直接接続をフラグします。

```
vcc: power @8 [side: top]
```

#### `ground` -- グランド基準

グランドピンはグランドプレーン（GND、AGND、DGNDなど）に接続します。DRCはグランドピンを電源ピンと同様に扱いますが、基準電位として認識します。

```
gnd: ground @4 [side: bottom]
```

#### `bidirectional` -- 双方向信号

双方向ピンは信号の駆動と受信の両方が可能です。I2Cデータライン（SDA）、データバス、GPIOピンで一般的です。DRCは同じネット上の複数の双方向ピンを許可します。

```
sda: bidirectional @5 [side: left]
```

#### `open_collector` -- オープンコレクタ/ドレイン

オープンコレクタ（またはオープンドレイン）出力は、動作に外部プルアップ抵抗が必要です。DRCは、オープンコレクタピンが電源レールへのプルアップパスを持つネットに接続されていない場合に警告します。

```
int_n: open_collector @3 [side: right]
```

#### `no_connect` -- 未接続

ピンが意図的に未使用であることを示します。DRCはこのピンの接続性チェックをスキップし、誤った「未接続ピン」警告を防止します。

```
nc: no_connect @6
```

### サイドヒント

オプションの `[side: ...]` ヒントは、回路図シンボル上でのピンの表示位置を制御します。

| サイド    | 一般的な用途                      |
|----------|----------------------------------|
| `left`   | 入力、制御信号                    |
| `right`  | 出力                              |
| `top`    | 電源供給（VCC、VDD）              |
| `bottom` | グランド、基板                    |

省略した場合、シンボルテンプレートがピン配置を自動的に決定します。

## 5. シンボルリファレンス

`symbol` フィールドは、回路図上で部品を描画するために使用するグラフィカルテンプレートを選択します。AELMは35のビルトインシンボルテンプレートを提供しています。

### 構文

```
symbol: template_name
```

パラメトリックテンプレートの場合、引数を渡します。

```
symbol: ic(left: 4, right: 4)
```

### 主要なシンボルテンプレート

| テンプレート          | 説明                           | 一般的な用途         |
|----------------------|-------------------------------|---------------------|
| `resistor`           | 抵抗器シンボル（ジグザグパターン）| 抵抗、ヒューズ      |
| `capacitor`          | 無極性コンデンサ               | セラミック、フィルム |
| `capacitor_polarized`| 有極性コンデンサ（+/-マーク付き）| 電解、タンタル      |
| `inductor`           | インダクタコイルシンボル        | インダクタ、チョーク |
| `diode`              | 標準ダイオード                 | 信号/整流           |
| `led`                | LED（光線矢印付き）            | LED                 |
| `zener`              | ツェナーダイオード              | 電圧レギュレータ    |
| `transistor_npn`     | NPNバイポーラトランジスタ       | BJT NPN             |
| `transistor_pnp`     | PNPバイポーラトランジスタ       | BJT PNP             |
| `transistor_nmos`    | NチャネルMOSFET               | NMOS FET            |
| `transistor_pmos`    | PチャネルMOSFET               | PMOS FET            |
| `op_amp`             | オペアンプ三角形               | オペアンプ、コンパレータ |
| `ic(left:N, right:M)`| 汎用IC（左N個、右M個のピン）   | IC、マイコン        |
| `connector(count:N)` | N個のピンを持つコネクタ         | ヘッダ、コネクタ    |
| `power_flag`         | 電源マーカー                   | VCC、3V3            |
| `gnd_flag`           | グランドマーカー               | GND、AGND           |

全35シンボルテンプレートの完全なカタログは[シンボルテンプレート](Stdlib-Symbols)を参照してください。

## 6. フットプリントブロック

`footprints` ブロックは、この部品と互換性のある物理的なPCBパッケージを指定します。デフォルトのフットプリントは常に指定し、オプションで代替品をリストします。

### 構文

```
footprints {
    default: "0603"
    alternatives: ["0402", "0805", "1206"]
}
```

- **`default`** -- プライマリフットプリントパッケージ。上書きが指定されない場合に使用されます。
- **`alternatives`** -- 設計時にユーザーが選択できる他の互換パッケージのリスト。

### パッケージ命名規則

フットプリント名は業界標準の規則に従います。

- **メトリック/インペリアルチップサイズ**: `"0402"`, `"0603"`, `"0805"`, `"1206"`
- **半導体パッケージ**: `"SOT-23"`, `"SOT-223"`, `"SOIC-8"`, `"TQFP-32"`
- **スルーホール**: `"DIP-8"`, `"TO-92"`, `"TO-220"`
- **コネクタ**: `"PinHeader_1x04"`, `"JST-XH-2"`

## 7. メタデータブロック

`metadata` ブロックは、部品に説明的なキーバリューペアを付加します。この情報はBOM生成、検索、ドキュメントに使用されます。すべての値は文字列または文字列配列です。

### 構文

```
metadata {
    description: "Chip resistor, thick film"
    categories: ["passive", "resistor"]
    manufacturer: "Yageo"
    part_number: "RC0603FR-0710KL"
    datasheet: "https://www.yageo.com/datasheet/RC0603.pdf"
}
```

一般的なメタデータキー:

| キー            | 型          | 説明                         |
|----------------|-------------|------------------------------|
| `description`  | 文字列      | 人間が読める説明              |
| `categories`   | 文字列配列  | 分類タグ                      |
| `manufacturer` | 文字列      | コンポーネントメーカー         |
| `part_number`  | 文字列      | メーカー型番                  |
| `datasheet`    | 文字列      | データシートURL               |

メタデータブロックは自由形式です。プロジェクトに関連する任意のキーバリューペアを追加できます。上表の主要キー以外のキーも、回路図に表示する**カスタムフィールド**として自動的に利用可能です — [フィールド表示](ja-DSL-Fields)を参照してください。

## 8. ユニットブロック

`units` ブロックは、単一の物理パッケージ内のサブユニットを定義します。デュアルオペアンプ、クワッドロジックゲート、マルチチャネルデバイスなどのマルチユニット部品に使用されます。

### コンセプト

デュアルオペアンプ（例: LM358）には、1つのICパッケージに2つの独立したオペアンプ回路が含まれています。各サブユニット（AとB）は独自の信号ピンセットを持ちますが、電源ピンはパッケージ全体で共有されます。

インスタンス化すると、各ユニットにはサフィックスが付きます: `U1A`, `U1B` など。

### 構文

```
part DualOpAmp {
    params {
        gain_bandwidth: Hertz = 1M
    }
    pins {
        // ユニットAの信号ピン
        non_inv_a: input @3
        inv_a: input @2
        out_a: output @1
        // ユニットBの信号ピン
        non_inv_b: input @5
        inv_b: input @6
        out_b: output @7
        // 共有電源ピン
        vcc: power @8 [side: top]
        gnd: ground @4 [side: bottom]
    }
    footprints {
        default: "SOIC-8"
        alternatives: ["DIP-8", "TSSOP-8"]
    }
    units {
        A {
            pins: [non_inv_a, inv_a, out_a]
            symbol: op_amp
        }
        B {
            pins: [non_inv_b, inv_b, out_b]
            symbol: op_amp
        }
    }
    metadata {
        description: "Dual operational amplifier"
        categories: ["analog", "op-amp"]
    }
}
```

### 明示的なピンマッピング (推奨)

`pins: { symbol_pin: part_pin, ... }` 形式で、ユニットの symbol の各ピンを part のピンに明示的に紐付けます。列挙順は symbol テンプレートが宣言するピン順序と一致させてください。

```
units {
    A {
        pins: {
            inp: inp_a     // op_amp の INP  <- part pin inp_a
            inm: inm_a     // op_amp の INM  <- inm_a
            out: out_a     // op_amp の OUT  <- out_a
            vcc: vcc       // op_amp の VCC  <- vcc (共有)
            vee: gnd       // op_amp の VEE  <- gnd (共有)
        }
        symbol: op_amp
    }
}
```

この形式は決定的: 各 part ピンは、symbol テンプレートが定義する symbol ピンの幾何学的位置に配置されます。実際のマルチユニット部品には必ずこちらの形式を使ってください。

### レガシー配列形式 (非推奨)

旧来の `pins: [part_pin_1, part_pin_2, ...]` 配列形式も引き続き受け付けますが `W-UNITS-LEGACY` 警告を出します。「リストの位置 = symbol ピンの index」という暗黙的な順序に依存しており、部品のパッド番号と symbol テンプレートのピン順序が一致しない場合に壊れます。新規コードでは上のマッピング形式を使ってください。

### ユニットのレンダリング方法

- 各ユニットは回路図上で独立したシンボル（`U1A`, `U1B`, …）として配置されます。
- マッピング形式またはレガシーリストで宣言したピンが、そのユニットのシンボルに描画されます。電源/グランドかどうかの特別扱いはありません。**どのピンをどのユニットに配置するかは完全にユーザーが決めます。**
- 各 part ピンは **ちょうど 1 つのユニット** に所属させてください。同じ part ピンを複数ユニットに列挙するとエラー (`E-UNITS-DUPLICATE-PIN-ASSIGNMENT`)。共有レール (VCC/GND) は、専用の power-block ユニットを別に定義して表現します (`op_amp_power` ビルトイン、#138)。
- どのユニットにも列挙されていないピンはどのユニットシンボルにも描画されません。そのピンへの接続は元の `U1` のまま残り、警告が出ます。部品定義を修正して、そのピンを少なくとも 1 つのユニットに割り当ててください。
- 各ユニットは異なる `symbol:` テンプレートを指定できます（混成ゲートを含むパッケージなど）。
- 親インスタンスの `rotation`, `mirror`, `lock`, インラインの `style { ... }` プロパティ、DRC 抑制は、すべてのユニットに伝播します。
- 配置ヒント（`place: pin_relative(U1.out_a)`）は、参照先のピンが属するユニットに解決されます。共有ピンをアンカーに指定するのは曖昧なのでレイアウト時にエラーになります。

### インスタンス命名

`U1: LM358` として宣言したインスタンスは、レイアウトおよび SVG 出力上で `U1A`, `U1B`, `U1_PWR` になります (1 ユニット = 1 シンボル)。元のリファレンス・デジグネータ (`U1`) とサフィックス (`A`, `B`, `_PWR`) は、レイアウト結果の `unit_mapping` フィールドに保存され、下流のツール (ネットリスト出力、PCB バックアノテーション) が個別のユニットを単一パッケージに復元できます。

### 展開を無効化する (`expand: false`)

**デフォルトの挙動**: マルチユニット部品 (`units {}` を持つ部品) でも、`expand:` を書かなければ **展開しません**。`part.symbol:` に記述したパッケージレベルのシンボル (`ic(left: 4, right: 4)` 等) が 1 つだけ描画されます。これは「IC は 1 シンボル」という一般的な慣習に合わせた設計で、分割表示は明示的に指示したときだけ行います。

展開する場合は `expand: true` を明示します。

```aelm
U1: LM358                   // デフォルト: パッケージ 1 シンボル
U2: LM358 expand: true      // 3 ユニット (U2A, U2B, U2_PWR) に展開
U3: LM358 expand: false     // 明示的にパッケージ描画 (デフォルトと同じ)
```

### ユニット個別配置 (#137)

マルチユニットのインスタンスに末尾の `{ Suffix: hints ... }` ブロックを付けると、各ユニットを独立して配置できます。ブロック内のヒント (`place:`, `rot:`, `mirror:`, `lock:`) は、そのサフィックスのユニットに対して親インスタンスのヒントを**置き換え**ます。列挙されていないユニットは親の値を継承します。

```
module M {
    instances {
        U1: LM358 {
            A:    place: (0, 0)
            B:    place: (0, 10) rot: 180
            _PWR: place: (10, 5)
        }
    }
}
```

ブロックがない場合、展開された全ユニットは親の `place:` / `rot:` / `mirror:` / `lock:` (または未指定なら力指向レイアウト) を共有します。`expand: false` 時はブロック自体が無視されます。

## 9. 完全な例

### シンプルなパッシブ部品 -- 抵抗

```
part Resistor {
    params {
        value: Ohm = 10k
        tolerance: Percent = 1
        power_rating: Watt = 0.125
    }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: resistor
    footprints {
        default: "0603"
        alternatives: ["0402", "0805", "1206"]
    }
    metadata {
        description: "Chip resistor, thick film"
        categories: ["passive", "resistor"]
        manufacturer: "Yageo"
        part_number: "RC0603FR-0710KL"
    }
}
```

### 半導体 -- NPNトランジスタ

```
part NPN_2N2222 {
    params {
        hfe_min: Float = 100
        vce_max: Volt = 40
        ic_max: Ampere = 600m
    }
    pins {
        base: input @1 [side: left]
        collector: output @2 [side: top]
        emitter: output @3 [side: bottom]
    }
    symbol: transistor_npn
    footprints {
        default: "SOT-23"
        alternatives: ["TO-92"]
    }
    metadata {
        description: "NPN general-purpose transistor"
        categories: ["semiconductor", "transistor", "bjt"]
        manufacturer: "ON Semiconductor"
        part_number: "MMBT2222A"
    }
}
```

### パラメトリックシンボルを使用したIC -- SPIフラッシュ

```
part SPIFlash {
    params {
        capacity: Integer = 8
    }
    pins {
        cs_n: input @1 [side: left]
        miso: output @2 [side: right]
        wp_n: input @3 [side: left]
        gnd: ground @4 [side: bottom]
        mosi: input @5 [side: left]
        sck: input @6 [side: left]
        hold_n: input @7 [side: left]
        vcc: power @8 [side: top]
    }
    symbol: ic(left: 5, right: 1)
    footprints {
        default: "SOIC-8"
        alternatives: ["DFN-8", "WSON-8"]
    }
    metadata {
        description: "SPI NOR flash memory"
        categories: ["memory", "flash", "spi"]
        manufacturer: "Winbond"
        part_number: "W25Q64JV"
    }
}
```

### マルチユニット部品 -- デュアルオペアンプ

```
part LM358 {
    params {
        gain_bandwidth: Hertz = 1M
        slew_rate: Float = 0.3
    }
    pins {
        // ユニットA
        out_a: output @1
        inv_a: input @2
        non_inv_a: input @3
        // ユニットB
        out_b: output @7
        inv_b: input @6
        non_inv_b: input @5
        // 共有電源
        vcc: power @8 [side: top]
        gnd: ground @4 [side: bottom]
    }
    symbol: op_amp
    footprints {
        default: "SOIC-8"
        alternatives: ["DIP-8", "TSSOP-8"]
    }
    units {
        A {
            pins: [non_inv_a, inv_a, out_a]
            symbol: op_amp
        }
        B {
            pins: [non_inv_b, inv_b, out_b]
            symbol: op_amp
        }
    }
    metadata {
        description: "Dual operational amplifier"
        categories: ["analog", "op-amp"]
        manufacturer: "Texas Instruments"
        part_number: "LM358DR"
    }
}
```

---

## 関連項目

- [はじめに](Getting-Started) -- 最初の回路を作成する
- [DSL概要](DSL-Overview) -- 完全な言語リファレンス
- [モジュール定義](DSL-Module-Definition) -- 部品を回路にインスタンス化する
- [接続](DSL-Connections) -- インスタンスを配線する
- [フィールド表示](ja-DSL-Fields) -- 回路図に何をどう表示するか制御する
- [シンボルテンプレート](Stdlib-Symbols) -- 35のビルトインシンボルの完全なカタログ
- [部品カタログ](Stdlib-Parts) -- 標準ライブラリ部品
- [DRCルール](DRC-Rules) -- 設計ルールチェックとピン型の検証
