# DSL 接続

> :book: [English version](en-DSL-Connections)

モジュール内の `connections` ブロックは、コンポーネントのピン同士をどのように配線するかを定義します。各接続文は回路図上の物理的な配線（またはネット）に直接対応します。このページでは、すべての接続構文とその使い方を解説します。

## 概要

接続は、コンポーネントインスタンス、モジュールポート、名前付きネット間の電気的な配線を記述します。モジュール定義の `connections { }` ブロック内に記述します：

```
module Example {
    instances {
        R1: Resistor(value: 10k)
        LED1: LED(color: red)
    }
    connections {
        R1.p2 -> LED1.a
    }
}
```

各接続文は `->` 演算子を使用して、左から右への信号の流れを示します。レンダラーはこれらの宣言を使って回路図上に配線を描画し、デザインルールチェック（DRC）を実行します。

## チェーン接続 (`->`)

チェーン接続は最も基本的な構文です。2つのピンを配線で接続します。

### 基本的なポイントツーポイント接続

```
connections {
    R1.p1 -> Q1.b
    Q1.c -> R2.p1
    R2.p2 -> GND1.pin
}
```

各行は、2つのピンリファレンス間に1本の配線セグメントを作成します。

### マルチホップチェーン

1つの文で複数のピンをチェーンできます。`->` 演算子は隣接する各ペアを接続します：

```
connections {
    PWR.pin -> R1.p1 -> Q1.c
}
```

これは、2つの別々の文を書くのと同等です：

```
connections {
    PWR.pin -> R1.p1
    R1.p1 -> Q1.c
}
```

マルチホップチェーンは、コンポーネントが直列に接続される線形的な信号パスに便利です：

```
connections {
    // Signal chain: input through filter stages
    INPUT.pin -> C1.p1 -> R1.p1 -> C2.p1 -> R2.p1 -> OUTPUT.pin
}
```

## ポートリファレンス

モジュールポート（`ports` ブロックで宣言）は、インスタンスプレフィックスなしのベアネームで参照します。ポートはモジュールの外部インターフェースとして機能します。

```
module Amplifier {
    ports {
        inp: input
        out: output
        vcc: power
        gnd: ground
    }
    instances {
        R_BIAS: Resistor(value: 100k)
        Q1: NPN()
    }
    connections {
        inp -> R_BIAS.p1          // モジュールポートからインスタンスピンへ
        R_BIAS.p2 -> Q1.b        // インスタンス間の接続
        Q1.c -> out               // インスタンスピンからモジュールポートへ
        vcc -> Q1.c               // 電源ポート
        Q1.e -> gnd               // グランドポート
    }
}
```

ポートリファレンスは、宣言されたポート名をそのまま使用します。ポートの方向（`input`、`output`、`power`、`ground`）は信号フローのセマンティクスを決定し、DRC によって検証されます。

## ネットリファレンス

名前付きネットは、共有の接続ポイントとして機能します。ネットに接続されたすべてのピンは、そのネット上の他のすべてのピンと電気的に結合されます。ネットは `nets` ブロックで宣言し、接続文ではベアネームで参照します：

```
module PowerDistribution {
    nets {
        vbus: power
        data_line: signal
    }
    instances {
        VCC1: VCC
        U1: MCU()
        U2: Sensor()
    }
    connections {
        VCC1.pin -> vbus          // 電源がネットに供給
        U1.vcc -> vbus            // MCU がネットから電力を取得
        U2.vcc -> vbus            // センサーがネットから電力を取得

        U1.sda -> data_line       // MCU データ出力
        U2.sda -> data_line       // センサーデータ入力
    }
}
```

ネットは、多くのコンポーネントが共通の信号（電源レール、バス、クロックライン）を共有する場合に特に便利です。個別のポイントツーポイント接続を書くと冗長になる場面で活用します。

## ネットタップ — 同一シンボルを複数箇所に配置

回路図の慣習では、GND の引き出しはどこでも同じ `GND` シンボルで描かれます。v0.3.1 以前の AELM は `GND1` / `GND2` / `GND3` のように個別インスタンス名を要求するため、電気的には1ネットでも図面上は3つの別ラベルとして描画されてしまいました。v0.3.1 から導入された `<id>: net <NetName>` インスタンス形式により、1つのネット宣言を起点に必要なだけの旗タップを配置でき、画面上のラベルはすべてネット名で揃います。

### ネットを1度だけ宣言（シンボル付き）

```
nets {
    GND: ground { symbol: gnd_flag }
    VCC: power  { symbol: power_flag }
}
```

`symbol:` ボディがタップ描画に使うテンプレートを決めます。省略時は `ground` → `gnd_flag`、`power` → `power_flag` がデフォルトです。

### ラベルのみネット (v0.4.2+)

`SDA` / `SCL` / `CLK` のような信号ネットは、旗グリフではなく配線スタブの上のテキストラベルで表現するのが慣習です。`label_only: true` を指定したネットのタップは、グリフを描画せずテキストのみで表示されます:

```
nets {
    SDA: signal { label_only: true }
}
instances {
    R1: Resistor                    place: (0, 0)
    S1: net SDA                     place: R1.p2(0, 3) rot: 270
}
```

ラベルのみタップも `place:` / `rot:` パイプラインを通ります。テキストは配線方向に追従（0° / -90° / +90°）し、決して上下逆さまには描画されません。

### タップごとのシンボル上書き (v0.4.2+)

個別のタップは自身の `{ symbol: ... }` ボディでネットのデフォルトシンボルを上書きできます。同じ GND ネットでアナロググランド（`gnd_triangle`）とシャーシグランド（`gnd_earth`）を混在させたいときなどに使います:

```
nets {
    GND: ground { symbol: gnd_flag }
}
instances {
    R1: Resistor                                    place: (0, 0)
    G1: net GND                                     place: R1.p2(0, 3)   // gnd_flag を継承
    G2: net GND { symbol: gnd_triangle }            place: R1.p1(0, 3)   // 信号グランド版
}
```

### ラベル位置オフセット (v0.4.2+)

`label_offset: (dx, dy)` で、デフォルトアンカー位置からラベルを指定グリッド数だけずらせます。ラベルが配線や他インスタンスと重なるときに使います:

```
S1: net SDA { label_offset: (1, 0) }    place: R1.p2(0, 3) rot: 270
```

VSCode エディタではラベル自体に独立したドラッグハンドルが付き、テキストをドラッグすると `label_offset: (dx, dy)` がソースに自動で書き戻されます。ドラッグはハーフピッチ（0.5 グリッド）にスナップし、R キーで基となるタップ（とラベル）を 90° 回転できます。

### タップをインスタンスとして配置

```
instances {
    R1: Resistor(value: 10k)        place: (0, 0)
    G1: net GND                     place: R1.p1(-2, 0)
    G2: net GND                     place: R1.p2(2, 0)
    V1: net VCC                     place: R1.p1(-2, 4)
}
connections {
    R1.p1 -> G1.pin
    R1.p2 -> G2.pin
    V1.pin -> R1.p1
}
```

タップは通常パーツと同じ `instances { }` ブロックに置けるので、`place:` / `rot:` / `mirror:` / `lock:` / `style { }` / `#G1` astyle セレクタなどがそのまま効きます。各タップは `pin` という1本のピンを持ちます。**画面上のラベルはタップの ID ではなくネット名**（`GND`、`VCC`）になります。

### 書き方のコツ

- タップへの接続は `<id>.pin` で明示（例: `Rin.p1 -> G2.pin`）。ルーターは通常のポイントツーポイントとして配線します
- ベアネーム接続 `Rin.p1 -> GND` は v0.4.2+ から*最近傍タップ*（マンハッタン距離）に書き換わります。ネット上の全タップに伸びるスター配線ではなく、最も近い旗インスタンスへの単一物理配線が生成されます
- タップ ID はモジュール内でユニークである必要があります（`G1`, `G2`, ...）。エディタの選択・ドラッグ・スタイル指定に使われます
- v0.4.2+ では `GND1: GND` / `VCC1: PWR` のような旧来の stdlib フラグインスタンスが自動的にネットタップに変換されます。同じプレフィックスを持つ複数インスタンス（`GND1` / `GND2` / `GND3`）は推論ネット名（`GND`）を共有し、キャンバスには統一されたラベルが1つだけ表示されます

### DRC

代表的な書き間違いを2つの警告でカバーします。

| コード | レベル | 発火条件 |
|------|--------|--------|
| `W_NET_TAP_ORPHAN` | 警告 | `<id>: net X` タップに `<id>.pin` でもベアネーム `X` でも接続が無いケース |
| `W_NET_UNUSED` | 警告 | `nets { X: ... }` 宣言に対してタップも接続参照も存在しないケース |
| `E_NET_TAP_UNKNOWN_NET` | エラー | `<id>: net X` の `X` がモジュールの `nets {}` で宣言されていない |

## バルク接続 (`[]`)

バルク接続は、複数のインスタンスの同じピンを1つのターゲットに配線します。多くの IC が同じ電源ピンを共有する電源分配に最適です。

### 構文

```
connections {
    [U1, U2, U3].vcc -> VCC1.pin
}
```

この1つの文で、`U1.vcc`、`U2.vcc`、`U3.vcc` のすべてを `VCC1.pin` に接続します。これは以下と同等です：

```
connections {
    U1.vcc -> VCC1.pin
    U2.vcc -> VCC1.pin
    U3.vcc -> VCC1.pin
}
```

### ユースケース

**電源分配：**

```
connections {
    [U1, U2, U3, U4].vcc -> VCC1.pin
    [U1, U2, U3, U4].gnd -> GND1.pin
}
```

**共有イネーブルライン：**

```
connections {
    [MEM1, MEM2, MEM3].cs -> MCU.chip_select
}
```

**共有リセット：**

```
connections {
    [U1, U2, U3].reset -> RESET_CTRL.out
}
```

## バス接続 (`[0:N]`)

バス接続は、2つのインスタンス間の連続するピン範囲を1つの文で配線します。データバスの反復的な個別ピン接続を省略できます。

### 構文

```
connections {
    MCU.D[0:7] -> Connector.pins[0:7]
}
```

これは `MCU.D0` を `Connector.pins0` に、`MCU.D1` を `Connector.pins1` に、とインデックス 7 まで接続します -- 合計 8 本の接続です。

### バスと個別配線の使い分け

バス接続を使うべき場面：
- データバスの接続（D0-D7、A0-A15）
- IC 間のパラレルインターフェースの配線
- ディスプレイデータラインの接続

個別配線を使うべき場面：
- ピン名が連番でない場合
- マッピングが1対1でない場合
- 特定の信号に異なるルーティングが必要な場合

### 使用例

**8ビットデータバス：**

```
connections {
    MCU.D[0:7] -> RAM.D[0:7]
}
```

**アドレスバス：**

```
connections {
    CPU.A[0:15] -> DECODER.A[0:15]
}
```

**ディスプレイインターフェース：**

```
connections {
    DRIVER.RGB[0:23] -> LCD.DATA[0:23]
}
```

## 配列ピンアクセス (`pin[N]`)

インデックス付きピン配列を持つ部品（コネクタ、IC パッケージ）では、インデックスで個別のピンにアクセスできます：

```
connections {
    J1.pin[1] -> R1.p1
    J1.pin[2] -> R2.p1
    J1.pin[3] -> R3.p1
}
```

配列ピンアクセスは、ピンが名前ではなく番号で識別されるコネクタ、ヘッダー、DIP/QFP パッケージでよく使われます：

```
connections {
    // コネクタ J1 の配線
    J1.pin[1] -> VCC1.pin           // Pin 1: 電源
    J1.pin[2] -> MCU.rx             // Pin 2: シリアル RX
    J1.pin[3] -> MCU.tx             // Pin 3: シリアル TX
    J1.pin[4] -> GND1.pin           // Pin 4: グランド
}
```

## Via ウェイポイント

Via ウェイポイントは、レイアウトエンジンへのルーティングヒントを提供します。配線が通過すべき中間のグリッド座標を指定します：

```
connections {
    Q1.c -> Q2.b via: (5, 4), (5, 10), (10, 10)
}
```

`Q1.c` から `Q2.b` への配線は、グリッドポイント (5,4)、(5,10)、(10,10) を順に通過するようにルーティングされます。

### ウェイポイントの使いどころ

- **混雑回避**: コンポーネントが密集するエリアを迂回して配線
- **美観制御**: 整理されたきれいな配線パスを作成
- **特定ルーティング**: 配線を特定の経路に強制的に通す

### グリッド座標

ウェイポイントは `place:` ディレクティブと同じグリッド座標系を使用します。各ポイントは回路図グリッド上の `(x, y)` ペアです：

```
connections {
    // コンポーネントクラスタを迂回するルート
    U1.out -> U2.inp via: (20, 5), (20, 15), (30, 15)

    // シンプルな L 字型ルート
    R1.p2 -> C1.p1 via: (10, 5)
}
```

## DRC への影響

デザインルールチェック（DRC）エンジンは、接続を電気的ルールに対して検証します。どのパターンがどのルールをトリガーするかを理解することで、正しい回路を記述できます。

| ルール | 説明 | トリガー条件 |
|--------|------|-------------|
| DRC-E001 | 未接続ピン | ピンに接続文がない |
| DRC-E002 | 電源ピンが電源ネットにない | 電源ピンが非電源ネットに接続されている |
| DRC-E003 | グランドピンがグランドネットにない | グランドピンが非グランドネットに接続されている |
| DRC-E004 | 出力同士の競合 | 2つの出力ピンが互いに接続されている |
| DRC-E005 | ドライバーのない入力 | 入力ピンに駆動する出力がない |

### 未接続ピンの扱い

ピンを意図的に未接続にする場合は、`no_connect` ディレクティブを使って DRC-E001 を抑制します：

```
connections {
    R1.p1 -> Q1.b
    Q1.c -> R2.p1
    Q1.e -> no_connect              // 意図的にフローティング
}
```

### よくある DRC エラーの回避

**DRC-E004 -- 出力の競合：**

```
// 間違い: 2つの出力が同じネットを駆動
connections {
    U1.out -> net_a
    U2.out -> net_a                 // DRC-E004!
}

// 正しい: トライステートまたはマルチプレクサを使用
connections {
    U1.out -> MUX.a
    U2.out -> MUX.b
    MUX.out -> net_a
}
```

**DRC-E005 -- ドライバーのない入力：**

```
// 間違い: ドライバーのない入力
connections {
    U1.inp -> R1.p1                 // R1.p1 はパッシブで、出力ではない
}

// 正しい: 出力が入力を駆動することを確認
connections {
    SENSOR.out -> R1.p1 -> U1.inp
}
```

## 完全な例

### シンプルな LED 回路

チェーン接続のみを使った基本的な回路：

```
use std::passive::Resistor
use std::semiconductor::LED
use std::power::{VCC, GND}

module SimpleLED {
    instances {
        PWR: VCC
        R1: Resistor(value: 330)
        LED1: LED(color: red)
        GND1: GND
    }
    connections {
        PWR.pin -> R1.p1 -> LED1.a
        LED1.k -> GND1.pin
    }
}
```

### 電源分配

バルク接続を使って複数の IC に電源を分配する例：

```
use std::power::{VCC, GND}
use std::passive::Capacitor
use std::digital::Buffer

module PowerDistribution {
    instances {
        VCC1: VCC
        GND1: GND
        U1: Buffer()
        U2: Buffer()
        U3: Buffer()
        // デカップリングコンデンサ
        C1: Capacitor(value: 100n)
        C2: Capacitor(value: 100n)
        C3: Capacitor(value: 100n)
    }
    connections {
        // バルク接続による電源レール
        [U1, U2, U3].vcc -> VCC1.pin
        [U1, U2, U3].gnd -> GND1.pin

        // デカップリングコンデンサ
        C1.p1 -> U1.vcc
        C1.p2 -> GND1.pin
        C2.p1 -> U2.vcc
        C2.p2 -> GND1.pin
        C3.p1 -> U3.vcc
        C3.p2 -> GND1.pin
    }
}
```

### データバス

パラレルデータインターフェースにバス接続を使った例：

```
use std::digital::{MCU, SRAM}
use std::power::{VCC, GND}

module DataBus {
    instances {
        CPU: MCU()
        MEM: SRAM()
        VCC1: VCC
        GND1: GND
    }
    connections {
        // 8ビットデータバス
        CPU.D[0:7] -> MEM.D[0:7]

        // アドレスバス
        CPU.A[0:14] -> MEM.A[0:14]

        // 制御信号
        CPU.we -> MEM.we
        CPU.oe -> MEM.oe
        CPU.cs -> MEM.cs

        // 電源
        [CPU, MEM].vcc -> VCC1.pin
        [CPU, MEM].gnd -> GND1.pin
    }
}
```

### 複合回路 -- 全接続タイプの組み合わせ

チェーン接続、ポートリファレンス、ネットリファレンス、バルク接続、バス接続、配列ピンアクセス、Via ウェイポイントをすべて組み合わせた回路：

```
use std::passive::{Resistor, Capacitor}
use std::semiconductor::{NPN, LED}
use std::digital::MCU
use std::power::{VCC, GND}
use std::connector::Header

module MixedCircuit {
    ports {
        data_in: input
        status_out: output
    }
    nets {
        vbus: power
        gnd_rail: ground
    }
    instances {
        VCC1: VCC
        GND1: GND
        MCU1: MCU()
        Q1: NPN()
        R1: Resistor(value: 10k)
        R2: Resistor(value: 330)
        C1: Capacitor(value: 100n)
        LED1: LED(color: green)
        J1: Header(pins: 4)
    }
    connections {
        // ネットとバルク接続による電源分配
        VCC1.pin -> vbus
        GND1.pin -> gnd_rail
        [MCU1, Q1].vcc -> vbus
        [MCU1, Q1].gnd -> gnd_rail

        // デカップリング
        C1.p1 -> vbus
        C1.p2 -> gnd_rail

        // ポートリファレンス
        data_in -> MCU1.rx
        MCU1.status -> status_out

        // Via ウェイポイント付きチェーン接続
        MCU1.gpio0 -> R1.p1 -> Q1.b via: (15, 10)
        Q1.c -> R2.p1 -> LED1.a
        LED1.k -> gnd_rail

        // コネクタへの配列ピンアクセス
        J1.pin[1] -> vbus
        J1.pin[2] -> MCU1.tx
        J1.pin[3] -> MCU1.rx
        J1.pin[4] -> gnd_rail

        // バス接続
        MCU1.D[0:3] -> J1.pin[5:8]
    }
}
```

## バンドル接続（`==`）

**ポートバンドル**（I2C、SPI、PowerRail、…）を使うモジュールでは、バンドル型ポート同士を `->` ではなく `==` で結びます。IR でバンドルは信号ごとのワイヤに展開されるため、下流ステージが `==` を見ることはありません。

```aelm
connections {
    MCU.i2c_out == SENSOR.i2c_in                // sda + scl のワイヤへ展開
    HUB.bus     == A.bus == B.bus == C.bus      // マルチドロップチェーン
    MCU.i2c_out.scl -> DEBUG.probe              // `.signal` アクセスで 1 信号だけ取り出し
}
```

完全な解説は [DSL ポートバンドル](DSL-Port-Bundle) にあります（`bundle { }` 宣言、`.signal` アクセス、マルチドロップ、`bundle.{TypeName}` astyle セレクタ、診断 `E_BUNDLE_001` – `E_BUNDLE_004`）。

## エッジスタイル (`[...]`)

接続の末尾（`via:` の後、`note:` の前）に `[key: value, ...]` を付けると、その接続の **見た目だけ** を変えられます。表示専用であり、ネットリスト・DRC 結果・配線トポロジは指定の有無で変わりません。ブロックだけを編集しても再ルーティングは走りません。

```aelm
connections {
    SRC.out -> AMP.in
    AMP.out -> SRC.fb [line_style: dashed, arrowhead: triangle, label: "FB"]
    AMP.out -> LOAD.in via: (20, 4) [endcap: dot, line_width: 2]
}
```

| キー | 値 | 効果 |
|------|----|------|
| `arrowhead` | `triangle`, `open`, `diamond`, `circle`, `none` | 接続の終点（`to`）側の矢印 |
| `arrowtail` | `triangle`, `open`, `diamond`, `circle`, `none` | 接続の始点（`from`）側の矢印 |
| `endcap` | `none`, `dot`, `tick`, `arrow` | ワイヤ終端のキャップ |
| `line_style` | `solid`, `dashed`, `dotted` | 線種。折れ線の全セグメントに適用 |
| `line_width` | 0 より大きい数値 | 線幅 |
| `label` | 文字列（複数行は `"\n"`） | 経路近傍のテキスト。`""` は何も描かない |

同じキーは `flow { }` の辺末尾の `[...]` でも使えます。`A.x -> B.y -> C.z [line_style: dashed]` のようなチェーンは、展開された全接続に同じブロックが適用されます。ブロックのない接続は従来どおりに描画されます。

誤りは `行:列` と修正ヒント付きで報告され、そのブロックは無視されます（接続は通常のワイヤとして描画）。

| コード | 重大度 | 原因 |
|--------|--------|------|
| `E_EDG_001` | エラー | 空ブロック `[]` |
| `E_EDG_002` | エラー | 未知のキー（ヒントに有効キー一覧） |
| `E_EDG_003` | エラー | 既知キーに未知の値（ヒントに有効値一覧） |
| `W_EDG_004` | 警告 | キーの重複（後勝ち） |
| `E_EDG_005` | エラー | `line_width` が 0 以下 |
| `W_EDG_006` | 警告 | `==` バンドル接続へのスタイルブロック。バンドル配線は固定スタイルのため効果なし |

CLI・VS Code 拡張（WASM）・言語サーバー・MCP ツールは、エッジスタイルを同じ診断・同じ描画で扱います。

## フローエッジと電気的 `->` の違い

`connections { }` 内の `->` は常に **電気的** — 2 つの電気ピン／ポート間に 1 本のワイヤを引きます。同じ `->` 記号でも `flow { }` ブロック内では **フローエッジ**（フローチャートの矢印）を意味し、決してワイヤには展開されません。2 つのコンテキストは厳格に分離されており、`flow { }` 内でピン付きエンドポイントを使うと `E_BD_002` エラーになります。

`flow { }` ブロック、ラベル付きエッジ（`->{yes}`）、`flow_node(...)` プリミティブについては [DSL ブロック図・フロー図](DSL-Block-Diagram) を参照してください。

## 関連ページ

- [DSL 概要](DSL-Overview) -- ファイル種別、ドキュメント構造、基本構文
- [モジュール定義](DSL-Module-Definition) -- モジュール定義の詳細な構文
- [DSL ブロック図・フロー図](DSL-Block-Diagram) -- `flow { }` エッジと `stereotype:`
- [DSL ポートバンドル](DSL-Port-Bundle) -- `bundle { }` と `==` 演算子
- [配置ヒント](DSL-Placement-Hints) -- グリッド上のコンポーネント配置の制御
- [DRC ルール](DRC-Rules) -- デザインルールチェックの完全なリスト
- [回路パターン](Circuit-Patterns) -- よく使われる回路パターンとベストプラクティス
