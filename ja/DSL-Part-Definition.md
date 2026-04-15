> 📖 [English version](../en/DSL-Part-Definition)

# DSL 部品定義

## 1. 概要

**part** は再利用可能なコンポーネントテンプレートを定義します。抵抗、トランジスタ、ICなどの電子部品の設計図にあたります。オブジェクト指向プログラミングにおけるクラスと同様に、partを一度定義すれば、`module` ブロック内で複数の**インスタンス**を作成できます。

```aelm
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

## 2. 基本構文

最小限の有効なpartには、少なくとも1つのピンとシンボル参照が必要です。

```aelm
part Resistor {
    params {
        value: Ohm = 10k
    }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: two_terminal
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

```aelm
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
    symbol: two_terminal
}
```

インスタンス作成時、デフォルト値のないパラメータは必ず指定する必要があります。デフォルト値のあるパラメータは上書きできます。

```aelm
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

Aelmは8つの電気型を定義しています。各型はDRC（設計ルールチェック）エンジンで使用される意味的情報を持ちます。

#### `input` -- 信号入力

入力ピンは、正確に1つの出力または双方向ソースによって駆動される必要があります。DRCは未接続の入力をエラーとしてフラグします。フローティング入力はほぼ常に設計ミスだからです。

```aelm
non_inv: input @3 [side: left]
```

#### `output` -- 信号出力

出力ピンはネット上に信号を駆動します。DRCは同じネットに複数の出力が接続されること（バスコンテンション）を防止します。1つの出力で複数の入力を駆動できます。

```aelm
out: output @1 [side: right]
```

#### `passive` -- パッシブ素子

パッシブピンには固有の方向性がありません。抵抗のリード、コンデンサのプレート、インダクタの端子など、2端子デバイスに使用されます。DRCはネット上の任意の数のパッシブピンを許可します。

```aelm
p1: passive @1
p2: passive @2
```

#### `power` -- 電源供給

電源ピンは電源レール（VCC、3V3、5Vなど）に接続します。DRCは電源ピンが適切な電源ネットに接続されていることを確認し、異なる電源ドメイン間の直接接続をフラグします。

```aelm
vcc: power @8 [side: top]
```

#### `ground` -- グランド基準

グランドピンはグランドプレーン（GND、AGND、DGNDなど）に接続します。DRCはグランドピンを電源ピンと同様に扱いますが、基準電位として認識します。

```aelm
gnd: ground @4 [side: bottom]
```

#### `bidirectional` -- 双方向信号

双方向ピンは信号の駆動と受信の両方が可能です。I2Cデータライン（SDA）、データバス、GPIOピンで一般的です。DRCは同じネット上の複数の双方向ピンを許可します。

```aelm
sda: bidirectional @5 [side: left]
```

#### `open_collector` -- オープンコレクタ/ドレイン

オープンコレクタ（またはオープンドレイン）出力は、動作に外部プルアップ抵抗が必要です。DRCは、オープンコレクタピンが電源レールへのプルアップパスを持つネットに接続されていない場合に警告します。

```aelm
int_n: open_collector @3 [side: right]
```

#### `no_connect` -- 未接続

ピンが意図的に未使用であることを示します。DRCはこのピンの接続性チェックをスキップし、誤った「未接続ピン」警告を防止します。

```aelm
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

`symbol` フィールドは、回路図上で部品を描画するために使用するグラフィカルテンプレートを選択します。Aelmは35のビルトインシンボルテンプレートを提供しています。

### 構文

```aelm
symbol: template_name
```

パラメトリックテンプレートの場合、引数を渡します。

```aelm
symbol: ic(left: 4, right: 4)
```

### 主要なシンボルテンプレート

| テンプレート          | 説明                           | 一般的な用途         |
|----------------------|-------------------------------|---------------------|
| `two_terminal`       | 汎用2ピンコンポーネント         | 抵抗、ヒューズ      |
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

```aelm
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

```aelm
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

メタデータブロックは自由形式です。プロジェクトに関連する任意のキーバリューペアを追加できます。

## 8. ユニットブロック

`units` ブロックは、単一の物理パッケージ内のサブユニットを定義します。デュアルオペアンプ、クワッドロジックゲート、マルチチャネルデバイスなどのマルチユニット部品に使用されます。

### コンセプト

デュアルオペアンプ（例: LM358）には、1つのICパッケージに2つの独立したオペアンプ回路が含まれています。各サブユニット（AとB）は独自の信号ピンセットを持ちますが、電源ピンはパッケージ全体で共有されます。

インスタンス化すると、各ユニットにはサフィックスが付きます: `U1A`, `U1B` など。

### 構文

```aelm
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

### ユニットのレンダリング方法

- 各ユニットは回路図上で独立したシンボルとして配置されます。
- 共有ピン（電源、グランド）は最初のユニットに付加されるか、別の電源シンボルとして表示されます。
- インスタンス命名: インスタンスが `U1` の場合、ユニットは `U1A` と `U1B` として表示されます。

## 9. 完全な例

### シンプルなパッシブ部品 -- 抵抗

```aelm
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
    symbol: two_terminal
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

```aelm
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

```aelm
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

```aelm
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
- [シンボルテンプレート](Stdlib-Symbols) -- 35のビルトインシンボルの完全なカタログ
- [部品カタログ](Stdlib-Parts) -- 標準ライブラリ部品
- [DRCルール](DRC-Rules) -- 設計ルールチェックとピン型の検証
