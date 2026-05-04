# DSL モジュール定義

> :book: [English version](en-DSL-Module-Definition)

**モジュール**は AELM で回路を構築するための基本単位です。コンポーネントのインスタンスをまとめ、配線し、必要に応じてポートを公開することで、他のモジュール内でサブ回路として再利用できます。

## 概要

モジュールには2つの種類があります：

- **トップレベル（フラット）モジュール** -- ポートを持たない独立した回路。完全な回路図シートを表します。
- **階層モジュール** -- `ports` ブロックを宣言することで、部品と同様に他のモジュール内でインスタンスとして使用可能になります。

どちらも同じ `module` キーワードと内部構文を使用します。

## 基本構文

最小限のモジュールは `instances` ブロックと `connections` ブロックのみで構成されます：

```
module LedDriver {
    instances {
        R1: Resistor(value: 330)
        D1: LED
        PWR: VCC
        GND1: GND
    }
    connections {
        PWR.pin -> R1.p1
        R1.p2 -> D1.a
        D1.k -> GND1.pin
    }
}
```

モジュールの一般的な構造は以下の通りです：

```
module ModuleName {
    stereotype: circuit  // オプション：レンダリングヒント（circuit / block_diagram / flow_chart）
    ports { ... }        // オプション：階層モジュール用
    style { ... }        // オプション：埋め込みスタイル
    instances { ... }    // コンポーネントインスタンス
    connections { ... }  // 配線接続
    flow { ... }         // オプション：フローチャートエッジ
    nets { ... }         // オプション：名前付きネット
}
```

`instances` 以外のブロックはすべてオプションです（純粋なフローチャートモジュールには `connections { }` が 1 つもありません）。ブロックの順序は自由ですが、上記の慣例的な順序を推奨します。

## ステレオタイプヒント

`stereotype:` はモジュール冒頭に書くオプションの 1 行で、レンダラに「どの図面スタイルを優先するか」を伝えます。値は `circuit`（既定、電気回路図用）、`block_diagram`、`flow_chart` の 3 種類。パース／IR／レイアウトの意味論は変わらず、あくまで視覚的な既定値の切り替えです。詳細と `block()` / `flow_node()` プリミティブ、診断 `E_BD_001` – `E_BD_004` は [DSL ブロック図・フロー図](DSL-Block-Diagram) を参照してください。

```
module PowerOnFlow {
    stereotype: flow_chart
    instances {
        START: flow_node(shape: start, label: "Power On")
        DONE:  flow_node(shape: end,   label: "Done")
    }
    flow {
        START -> DONE
    }
}
```

## スタイルブロック

`style` ブロックはモジュール内に `.astyle` と同じ CSS ライクなルールを直接記述できます。外部 `.astyle` ファイルを使わずにスタイルを指定できるため、特に Markdown 埋め込みで有用です。

### 構文

```
module MyCircuit {
    style {
        * {
            stroke_color: #333333;
        }
        Resistor {
            stroke_color: #0000ff;
        }
        #R1 {
            opacity: 0.6;
        }
    }
    instances { ... }
    connections { ... }
}
```

### セレクタ

モジュールスタイルブロックでは3種類のセレクタが使えます：

| セレクタ | 構文 | 説明 |
|---------|------|------|
| ユニバーサル | `*` | モジュール内の全コンポーネントにマッチ |
| タイプ | `Resistor` | 特定の部品タイプの全インスタンスにマッチ |
| ID | `#R1` | 特定のインスタンスにマッチ |

### カスケード優先度

モジュールスタイルは外部 `.astyle` ファイルより優先されます。詳細は [スタイルリファレンス](Style-Reference) のカスケード順序を参照してください。

## ポートブロック

`ports` ブロックはモジュールの外部インターフェースを宣言し、再利用可能なサブ回路に変換します。ポートを持たないモジュールはトップレベルモジュールとなり、他のモジュール内でインスタンス化できません。

### 構文

```
ports {
    port_name: electrical_type direction side.slot
}
```

各ポート宣言には4つの構成要素があります：

| 構成要素 | 説明 | 値 |
|----------|------|-----|
| `port_name` | モジュール内で一意なポート名 | snake_case または UPPER |
| `electrical_type` | 電気的分類 | `passive`, `power`, `input`, `output`, `ground` |
| `direction` | 信号方向 | `in`, `out`, `inout` |
| `side.slot` | モジュール境界上の物理的配置 | `left.N`, `right.N`, `top.N`, `bottom.N` |

### 方向

- **`in`** -- 信号がモジュールに入る方向（例：入力ピン、電源供給）
- **`out`** -- 信号がモジュールから出る方向（例：出力ピン）
- **`inout`** -- 双方向信号（例：I2C データライン、パッシブ接続）

### サイドとスロットの配置

`side.slot` の値は、モジュールがシンボルとして描画される際にポートが境界のどこに表示されるかを決定します。スロットは1始まりのインデックスです：

```
            top.1  top.2  top.3
            |      |      |
       +----+------+------+----+
       |                       |
left.1-+                       +-right.1
       |                       |
left.2-+                       +-right.2
       |                       |
       +----+------+------+----+
            |      |      |
         bottom.1 bottom.2 bottom.3
```

### 例

```
module Amplifier {
    ports {
        inp: passive in left.1
        out: passive out right.1
        vcc: power in top.1
        gnd: power in bottom.1
    }
    instances {
        Q1: NPN place: (5, 8)
        RC1: Resistor(value: 1k) place: Q1.c(0, -4)
        RE1: Resistor(value: 100) place: Q1.e(0, 4)
        RB1: Resistor(value: 47k) place: Q1.b(-4, 0)
    }
    connections {
        inp -> RB1.p1
        RB1.p2 -> Q1.b
        vcc -> RC1.p1
        RC1.p2 -> Q1.c
        Q1.e -> RE1.p1
        RE1.p2 -> gnd
        Q1.c -> out
    }
}
```

`connections` ブロック内では、ポート名を直接接続端点として使用できます（例：`inp -> RB1.p1`）。モジュールがインスタンス化されると、これらのポートはインスタンスのピンになります。

## インスタンスブロック

`instances` ブロックは、現在のモジュール内に部品（または他のモジュール）の名前付きインスタンスを作成します。

### 基本構文

```
instances {
    INSTANCE_NAME: PartType
    INSTANCE_NAME: PartType(param: value, param2: value2)
}
```

- **`INSTANCE_NAME`** -- モジュール内で一意な名前（UPPER_SNAKE_CASE または PascalCase）
- **`PartType`** -- インスタンス化する部品またはモジュール（PascalCase）
- **パラメータ** -- 括弧内でデフォルトのパラメータ値をオーバーライド

```
instances {
    R1: Resistor(value: 10k)
    C1: Capacitor(value: 100n)
    U1: OpAmp
    PWR: VCC
    GND1: GND
}
```

### 配置ヒント

配置ヒントは、回路図グリッド上の各インスタンスの位置と向きを制御します。パラメータの括弧内**ではなく**、インスタンスレベルのプロパティとして記述します。

```
instances {
    Q1: NPN place: (5, 8)
    RC1: Resistor(value: 1k)
        place: Q1.c(0, -4)
        rot: 90
}
```

すべての配置ヒントはオプションです。省略した場合、レイアウトエンジンが自動的に位置と向きを決定します。

#### `place: (x, y)` -- 絶対配置

インスタンスをグリッド座標 `(x, y)` に配置します：

```
instances {
    Q1: NPN place: (5, 8)
    PWR: VCC place: (5, 1)
    GND1: GND place: (5, 15)
}
```

#### `place: Instance.pin(dx, dy)` -- ピン相対配置

他のインスタンスのピンを基準に、オフセット `(dx, dy)` で配置します：

```
instances {
    Q1: NPN place: (5, 8)
    RC1: Resistor place: Q1.c(0, -4)    // Q1のコレクタから上に4グリッド単位
    R_BIAS: Resistor place: Q1.b(-2, 0) // Q1のベースから左に2グリッド単位
}
```

これにより関連部品が視覚的に近くに配置され、基準インスタンスが移動しても相対位置が維持されます。

#### `anchor: pin_name` -- アンカーピン

デフォルトでは、インスタンスは原点で配置されます。`anchor` ヒントは、配置の基準点として使用するピンを変更します：

```
instances {
    R1: Resistor(value: 10k)
        place: (10, 5)
        anchor: p2     // 原点ではなく p2 が (10, 5) に配置される
}
```

#### `rot: degrees` -- 回転

インスタンスを `0`、`90`、`180`、`270` 度（時計回り）で回転します：

```
instances {
    R1: Resistor(value: 10k)
        place: (5, 5)
        rot: 90         // 時計回りに90度回転（垂直方向）
    R2: Resistor(value: 4.7k)
        place: (10, 5)
        rot: 270        // 時計回りに270度回転
}
```

#### `mirror: axis` -- ミラー

インスタンスを指定軸で反転（フリップ）します：

- `mirror: horizontal` -- 左右反転
- `mirror: vertical` -- 上下反転
- `mirror: both` -- 両軸反転（ミラー付き180度回転に相当）

```
instances {
    Q1: PNP
        place: (5, 8)
        mirror: horizontal  // PNP の慣例に合わせて水平反転
}
```

#### `nc:` -- 未接続ピン抑制

意図的に未接続にするピンの DRC-E001 警告を抑制する。

```
instances {
    U1: MCU nc: [gpio5, gpio6]   // 指定ピンのみ抑制
    ANT1: Antenna nc: all        // このインスタンスの全ピンを抑制
}
```

`nc: all` はインスタンスの全ピンの未接続警告を抑制する。`nc: [pin1, pin2]` はカンマ区切りのピン名リストを受け取る。パート定義がスコープ内にある場合、LSP はブラケット内でピン名の補完を提供する。

`nc:` で指定され、かつワイヤーが接続されていないピンのスタブ先端には、レンダラーが **✗ マーク** を描画する。意図的な未接続をスケマティックキャンバス上で即座に視認できる。

#### `show_pin_labels:` -- インスタンス単位のピンラベル表示制御

インスタンスのすべてのピン名ラベルを強制的に表示／非表示にする。シンボルテンプレートの `show_label` デフォルトを上書きする。

```
instances {
    J1: Connector8 place: (0, 0)                          // テンプレート既定（ラベル表示）
    J2: Connector8 place: (10, 0) show_pin_labels: false  // すべてのピン名を非表示
    GND1: GndFlag place: (5, 5) show_pin_labels: true     // 既定で隠れている gnd_flag ラベルを強制表示
}
```

`show_pin_labels: false` は、汎用的な `pin_1` … `pin_N` がキャンバスを圧迫する密集したコネクタバンクで特に有用。`show_pin_labels: true` はテンプレート側でラベルが既定非表示のシンボルに対する明示的なオプトイン。

このヒントはインスタンス上のすべてのピンに適用される。カスケード優先順は *インスタンスヒント > スタイルシート `pin_labels:` > テンプレート既定*。ピン個別の表示制御は意図的に未実装 — 必要なユースケースがあればイシューを起票してほしい。

#### `pins: { canonical: alias, ... }` -- インスタンス単位のピン名オーバーライド

ワンオフの `part` を書かずに、単一インスタンスのピン名を別名に置き換える。最も一般的なユースケースは、汎用 stdlib の `Connector4` に `pin_1` … `pin_4` ではなく意味のあるラベル (`vcc`, `gnd`, `tx`, `rx`) を与えること。

```
instances {
    J1: Connector4 place: (0, 0) pins: { pin_1: vcc, pin_2: gnd, pin_3: tx, pin_4: rx }
    J2: Connector8 place: (10, 0) pins: { pin_1: vcc_3v3, pin_2: gnd, pin_3: swdio, pin_4: swclk }
}
connections {
    J1.vcc -> Reg.out      // 接続では別名が使える — pin_1 に解決される
    J1.pin_2 -> Reg.gnd    // 同じ物理ピンに対してキャノニカル名も有効
}
```

挙動:

- **本体幅** はコネクタおよび IC で最長の*別名*に応じて自動拡張される。レンダ後の本体は新しいラベルに合うサイズになる（例: `swdio` は `pin_3` より幅広）。
- **SVG ラベル** は別名が設定されている場合は別名を、未設定なら正規名を表示。
- **接続** はどちらの形式も受け付ける — `J1.vcc` と `J1.pin_1` は配線・DRC で同じ物理ピンに解決される。
- **パッド番号** (`@N`、ピンスタブの上に表示) は影響を受けず、常にパートのフットプリントパッド番号を反映する。

エントリの順序は問わない。同じ正規ピンを 2 回列挙した場合は最後のエントリのみが採用される。同パートの他ピンの正規名と衝突する別名は現状検出していない — その場合は接続解決で別名が優先されるため、意図的にピン名を「入れ替える」のでない限り避けるべき。

#### `style { ... }` -- インラインスタイル

インスタンスに直接スタイルプロパティを適用します。外部 `.astyle` ファイルを使わずに、色、線幅、透明度などを指定できます。インラインスタイルはカスケードで最高優先度を持ちます。

```
instances {
    R1: Resistor(value: 10k) style {
        stroke_color: #ff0000;
        stroke_width: 0.3mm;
    }
    R2: Resistor(value: 4.7k) style {
        opacity: 0.5;
    }
}
```

プロパティ構文は `.astyle` と同一で、セミコロンで区切ります。使用可能なプロパティについては [スタイルリファレンス](Style-Reference) を参照してください。

Markdown 埋め込み（` ```aelm ` コードブロック）では外部スタイルファイルを参照できないため、インラインスタイルが唯一のスタイル指定方法です。

#### ヒントの組み合わせ

複数のヒントを1つのインスタンスに組み合わせることができます。順序は問いません：

```
instances {
    Q1: NPN place: (5, 8)
    RC1: Resistor(value: 1k)
        place: Q1.c(0, -4)
        rot: 90
        anchor: p1
    Q2: PNP
        place: (15, 8)
        rot: 180
        mirror: horizontal
    R1: Resistor(value: 10k)
        place: (10, 5)
        rot: 90
        style {
            stroke_color: #ff0000;
        }
}
```

## 接続ブロック

`connections` ブロックは `->` 演算子を使ってピンとポートを配線します：

```
connections {
    PWR.pin -> R1.p1
    R1.p2 -> Q1.c
    Q1.e -> GND1.pin
    port_name -> R1.p1     // モジュールポートの接続
}
```

チェーン接続、バス配線、ネットラベルなどの完全な接続構文については [DSL 接続](DSL-Connections) を参照してください。

## ネットブロック

`nets` ブロックは、オプションの電気的タイプ分類を持つ名前付きネットを宣言します。名前付きネットは重要な信号に明示的なラベルを提供し、回路図の可読性を向上させます。

```
nets {
    vbus: power
    data_line: bidirectional
    clk: signal
}
```

### ネット名の書き方

ネット名は通常の識別子規則（先頭が英字または `_`、続いて英数字 / `_`）に加えて、先頭の `+` / `-` を許容します。これにより、回路図の慣例的な電源名（`+5V`、`+3V3`、`-12V` など）をそのままネット名として宣言できます。先頭記号もネット名の一部として扱われ、パース → IR → レイアウト → ラベル描画まで文字列としてそのまま保持されます。

```
nets {
    +5V:   power            // 正電源
    +3V3:  power
    -12V:  power            // 負電源
    VEE:   power
    AVDD:  power
    DGND:  ground
    AGND:  ground
}
```

ネットタップはネット名を直接参照します：

```
instances {
    V1: net +5V    place: U1.vcc(0, -3)
    V2: net -12V   place: U1.vee(0, 2)
    G1: net DGND   place: R1.p1(-2, 0)
}
```

名前付きネットは `connections` ブロック内で参照でき、直接配線を描かずに複数のピンを同じ論理信号に接続できます：

```
module PowerDistribution {
    instances {
        REG1: Regulator place: (5, 5)
        C1: Capacitor(value: 100n) place: (10, 5)
        C2: Capacitor(value: 10u) place: (15, 5)
    }
    nets {
        vbus: power
    }
    connections {
        REG1.out -> vbus
        vbus -> C1.p1
        vbus -> C2.p1
    }
}
```

## 階層設計

`ports` ブロックを持つモジュールは、部品と同様に他のモジュール内でインスタンス化できます。これにより、複雑な回路をよりシンプルで再利用可能なサブ回路から構成する階層的な回路設計が可能になります。

### モジュールをインスタンスとして使用

```
module Amplifier {
    ports {
        inp: passive in left.1
        out: passive out right.1
        vcc: power in top.1
        gnd: power in bottom.1
    }
    instances {
        Q1: NPN place: (5, 8)
        RC1: Resistor(value: 1k) place: Q1.c(0, -4)
        RB1: Resistor(value: 47k) place: Q1.b(-4, 0)
    }
    connections {
        inp -> RB1.p1
        RB1.p2 -> Q1.b
        vcc -> RC1.p1
        RC1.p2 -> Q1.c
        Q1.c -> out
    }
}

module MainBoard {
    instances {
        AMP1: Amplifier place: (5, 8)
        AMP2: Amplifier place: (15, 8)
        PWR: VCC place: (10, 1)
        GND1: GND place: (10, 20)
    }
    connections {
        PWR.pin -> AMP1.vcc
        PWR.pin -> AMP2.vcc
        AMP1.gnd -> GND1.pin
        AMP2.gnd -> GND1.pin
        AMP1.out -> AMP2.inp
    }
}
```

### ポートとピンの対応

モジュールがインスタンス化されると、そのポートはインスタンスのピンになります。上記の例では、`AMP1.out` は `Amplifier` モジュールの `out` ポートを参照しています。`AMP1.out -> AMP2.inp` という接続は、最初のアンプの出力を2番目のアンプの入力に配線します。

### エディタでのドリルダウン

VSCode エディタでは、モジュールインスタンスにドリルダウンして内部回路を表示・編集できます。階層インスタンスをダブルクリックすると、新しいエディタタブでサブ回路が開き、内部のインスタンスと接続が表示されます。

## 完全な例

### 例1：シンプルなフラットモジュール（LED ドライバ）

ポートを持たないトップレベルモジュール -- 完全な独立回路：

```
use std::passive::Resistor
use std::semiconductor::LED
use std::power::{VCC, GND}

module LedDriver {
    instances {
        R1: Resistor(value: 330) place: (5, 5) rot: 90
        D1: LED place: R1.p2(0, 3)
        PWR: VCC place: (5, 1)
        GND1: GND place: (5, 12)
    }
    connections {
        PWR.pin -> R1.p1
        R1.p2 -> D1.a
        D1.k -> GND1.pin
    }
}
```

### 例2：階層モジュール（サブ回路としてのアンプ）

再利用可能なアンプモジュールをメインボードで2回使用：

```
use std::passive::Resistor
use std::semiconductor::NPN
use std::power::{VCC, GND}

/// コモンエミッタ増幅段
module Amplifier {
    ports {
        inp: passive in left.1
        out: passive out right.1
        vcc: power in top.1
        gnd: power in bottom.1
    }
    instances {
        Q1: NPN place: (5, 8)
        RC1: Resistor(value: 1k)
            place: Q1.c(0, -4) rot: 90
        RE1: Resistor(value: 100)
            place: Q1.e(0, 4) rot: 90
        RB1: Resistor(value: 47k)
            place: Q1.b(-4, 0)
    }
    connections {
        inp -> RB1.p1
        RB1.p2 -> Q1.b
        vcc -> RC1.p1
        RC1.p2 -> Q1.c
        Q1.e -> RE1.p1
        RE1.p2 -> gnd
        Q1.c -> out
    }
}

/// 2段アンプボード
module MainBoard {
    instances {
        AMP1: Amplifier place: (5, 10)
        AMP2: Amplifier place: (20, 10)
        PWR: VCC place: (12, 1)
        GND1: GND place: (12, 20)
    }
    connections {
        PWR.pin -> AMP1.vcc
        PWR.pin -> AMP2.vcc
        AMP1.gnd -> GND1.pin
        AMP2.gnd -> GND1.pin
        AMP1.out -> AMP2.inp
    }
}
```

### 例3：ネット付きモジュール

名前付きネットを使った電源と共有信号の分配：

```
use std::passive::{Resistor, Capacitor}
use std::power::{VCC, GND}

module PoweredSensorArray {
    instances {
        REG1: Regulator place: (5, 5)
        C_IN: Capacitor(value: 10u) place: (2, 8)
        C_OUT: Capacitor(value: 100n) place: (8, 8)
        S1: TemperatureSensor place: (15, 5)
        S2: TemperatureSensor place: (15, 12)
        R_PULL: Resistor(value: 4.7k) place: (12, 2)
        GND1: GND place: (10, 18)
    }
    nets {
        v_reg: power
        sensor_bus: bidirectional
    }
    connections {
        REG1.out -> v_reg
        C_IN.p1 -> REG1.in
        C_IN.p2 -> GND1.pin
        C_OUT.p1 -> v_reg
        C_OUT.p2 -> GND1.pin
        v_reg -> S1.vcc
        v_reg -> S2.vcc
        v_reg -> R_PULL.p1
        R_PULL.p2 -> sensor_bus
        S1.data -> sensor_bus
        S2.data -> sensor_bus
        S1.gnd -> GND1.pin
        S2.gnd -> GND1.pin
    }
}
```

---

## 関連項目

- [DSL 概要](DSL-Overview) -- 言語の概要とファイル種別
- [クイックスタート](Getting-Started) -- はじめてのガイド
- [部品定義](DSL-Part-Definition) -- カスタム部品の定義
- [接続](DSL-Connections) -- 接続構文の完全なリファレンス
- [配置ヒント](DSL-Placement-Hints) -- 配置ヒントの詳細リファレンス
