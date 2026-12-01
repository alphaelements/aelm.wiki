> 📖 [English version](en-Stdlib-Symbols)

# シンボルテンプレートカタログ

## 1. 概要

シンボルテンプレートは、回路図上の電子部品の**グラフィカルな表現**を定義します。各テンプレートは以下を指定します。

- **ボディ形状** -- コンポーネントの外形（矩形、三角形、ジグザグなど）
- **ピン位置** -- 接続スタブの配置位置（整数グリッド上）
- **ピンラベル** -- 各ピンの横に表示される名前

AELMは、受動部品、半導体、能動デバイス、パラメトリックIC/コネクタ、電源/グランドフラグをカバーする**35個の組み込みシンボルテンプレート**を提供しています。

> **シンボルとパーツの違い** — シンボルは「図形」だけ。[パーツ](ja-DSL-Part-Definition) はシンボルを*参照する*名前付き部品で、ピン名・フットプリント・パラメータといった電気的情報を追加する。[stdlib のパーツ](ja-Stdlib-Parts)（`Resistor`、`OpAmp` など）は、ビルトインシンボル（`resistor`、`op_amp`）を選んでピンとフットプリントを宣言した薄いラッパーに過ぎない。ビルトインシンボルは AELM バイナリに焼き込まれており、`use` 文なしで常に使える。

> 組み込みに無い形状が必要な場合は `symbol {}` ブロックでインライン定義できます。[カスタムシンボル記述](ja-Symbol-Authoring) 参照。

## 2. 使い方

`part` 定義内で `symbol:` プロパティを使ってシンボルテンプレートを参照します。

```
// 固定テンプレート（パラメータなし）
part Resistor {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: resistor
}

// パラメトリックテンプレート
part ATmega328P {
    pins {
        PB0: bidirectional @1
        PB1: bidirectional @2
        // ... 他のピン
    }
    symbol: ic(left: 14, right: 14)
}
```

パラメトリックテンプレートの場合、テンプレート名の後に括弧内で引数を渡します。

## 3. 2端子部品

2端子部品は2つのピン（通常 `p1` が左、`p2` が右）を持ち、その間に水平方向のボディがあります。

### `resistor`

抵抗器シンボル。ジグザグパターンで描画されます。

```
part Resistor {
    params { value: Ohm = 10k }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: resistor
}
```

| ピン | 位置 | 説明 |
|------|------|------|
| p1   | 左   | 端子1 |
| p2   | 右   | 端子2 |

### `resistor_vertical`

矩形（ボックス）ボディ。汎用2端子部品に適しています。

```
part GenericTwoPin {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: resistor_vertical
}
```

### `capacitor`

無極性コンデンサを表す平行板シンボル。

```
part Capacitor {
    params { value: Farad = 100n }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: capacitor
}
```

### `capacitor_polarized`

有極性コンデンサ。負極側に曲線プレートが描画されます。

```
part ElectrolyticCap {
    params { value: Farad = 47u }
    pins {
        p1: passive @1    // +（正極）
        p2: passive @2    // -（負極）
    }
    symbol: capacitor_polarized
}
```

| ピン | 位置 | 説明 |
|------|------|------|
| p1   | 左   | 正極端子 |
| p2   | 右   | 負極端子 |

### `inductor`

コイル（ループ状の弧）シンボル。

```
part Inductor {
    params { value: Henry = 10u }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: inductor
}
```

### `fuse`

ヒューズを表す矩形ボックスシンボル。

```
part Fuse {
    params { rating: Ampere = 1 }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: fuse
}
```

### `ferrite_bead`

塗りつぶし矩形シンボル。

```
part FerriteBead {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: ferrite_bead
}
```

### `potentiometer`

抵抗器ボディに矢印（ワイパー）が下方向に付いたシンボル。3ピンです。

```
part Potentiometer {
    params { value: Ohm = 10k }
    pins {
        p1: passive @1
        p2: passive @2
        wiper: passive @3
    }
    symbol: potentiometer
}
```

| ピン   | 位置 | 説明 |
|--------|------|------|
| p1     | 左   | 端子1 |
| p2     | 右   | 端子2 |
| wiper  | 下   | ワイパー（スライダー） |

### `transformer`

2つの結合コイルシンボル。4ピンです。

```
part Transformer {
    params { ratio: Number = 1 }
    pins {
        pri1: passive @1
        pri2: passive @2
        sec1: passive @3
        sec2: passive @4
    }
    symbol: transformer
}
```

| ピン | 位置 | 説明 |
|------|------|------|
| pri1 | 左   | 一次巻線 1 |
| pri2 | 左   | 一次巻線 2 |
| sec1 | 右   | 二次巻線 1 |
| sec2 | 右   | 二次巻線 2 |

### `battery`

長短プレートの電池シンボル。

```
part Battery {
    params { voltage: Volt = 3.3 }
    pins {
        pos: passive @1
        neg: passive @2
    }
    symbol: battery
}
```

| ピン | 位置 | 説明 |
|------|------|------|
| pos  | 左   | 正極端子 |
| neg  | 右   | 負極端子 |

## 4. ダイオード

ダイオードシンボルは三角形とバーの形状を共有し、種類によってバリエーションがあります。すべて2ピン: `a`（アノード、左）、`k`（カソード、右）。

### `diode`

標準ダイオード -- 右向き三角形とカソード側の垂直バー。

```
part Diode {
    pins {
        a: passive @1    // アノード
        k: passive @2    // カソード
    }
    symbol: diode
}
```

### `led`

発光ダイオード -- 標準ダイオード形状に2本の小矢印（光線）が付加されます。

```
part LED {
    params { color: String = "red" }
    pins {
        a: passive @1
        k: passive @2
    }
    symbol: led
}
```

### `zener`

ツェナーダイオード -- カソード側のバーが折れ曲がった形状（Z字型の端部）。

```
part ZenerDiode {
    params { voltage: Volt = 3.3 }
    pins {
        a: passive @1
        k: passive @2
    }
    symbol: zener
}
```

### `schottky`

ショットキーダイオード -- カソード側のバーにノッチ（S字型の端部）があります。

```
part SchottkyDiode {
    pins {
        a: passive @1
        k: passive @2
    }
    symbol: schottky
}
```

### `tvs`

トランジェント電圧サプレッサ -- 双方向ダイオードシンボル。

```
part TVS {
    params { voltage: Volt = 5 }
    pins {
        a: passive @1
        k: passive @2
    }
    symbol: tvs
}
```

## 5. トランジスタ

トランジスタシンボルにはBJTとMOSFETのバリエーションがあります。BJTは `b`（ベース）、`c`（コレクタ）、`e`（エミッタ）。MOSFETは `g`（ゲート）、`d`（ドレイン）、`s`（ソース）。

### BJT -- バイポーラ接合トランジスタ

#### `transistor_npn`

NPN型BJT。円形ボディで、エミッタの矢印が**外向き**（ベースから離れる方向）です。

```
part NPN {
    pins {
        b: input @1       // ベース
        c: output @2      // コレクタ
        e: output @3      // エミッタ
    }
    symbol: transistor_npn
}
```

| ピン | 位置 | 説明 |
|------|------|------|
| b    | 左   | ベース |
| c    | 右上 | コレクタ |
| e    | 右下 | エミッタ |

#### `transistor_pnp`

PNP型BJT。エミッタの矢印が**内向き**（ベースに向かう方向）です。

```
part PNP {
    pins {
        b: input @1
        c: output @2
        e: output @3
    }
    symbol: transistor_pnp
}
```

### MOSFET -- 金属酸化膜半導体電界効果トランジスタ

MOSFETはチャネル型（N/P）とモード（エンハンスメント/デプレション）の組み合わせで4種類あります。

#### `transistor_nmos`

汎用Nチャネル MOSFET。

```
part NMOS {
    pins {
        g: input @1       // ゲート
        d: output @2      // ドレイン
        s: output @3      // ソース
    }
    symbol: transistor_nmos
}
```

| ピン | 位置 | 説明 |
|------|------|------|
| g    | 左   | ゲート |
| d    | 右上 | ドレイン |
| s    | 右下 | ソース |

#### `transistor_pmos`

Pチャネル MOSFET（矢印の方向が反転）。

```
part PMOS {
    pins {
        g: input @1
        d: output @2
        s: output @3
    }
    symbol: transistor_pmos
}
```

#### `transistor_nmos_enh` / `transistor_nmos_dep`

明示的なモードを持つNチャネル MOSFET:

- **エンハンスメントモード** (`_enh`): 破線チャネル（ノーマリーオフ）
- **デプレションモード** (`_dep`): 実線チャネル（ノーマリーオン）

```
part NMOS_Enhancement {
    pins { g: input @1; d: output @2; s: output @3 }
    symbol: transistor_nmos_enh
}

part NMOS_Depletion {
    pins { g: input @1; d: output @2; s: output @3 }
    symbol: transistor_nmos_dep
}
```

#### `transistor_pmos_enh` / `transistor_pmos_dep`

明示的なモードを持つPチャネル MOSFET:

```
part PMOS_Enhancement {
    pins { g: input @1; d: output @2; s: output @3 }
    symbol: transistor_pmos_enh
}

part PMOS_Depletion {
    pins { g: input @1; d: output @2; s: output @3 }
    symbol: transistor_pmos_dep
}
```

## 6. 能動部品

### `op_amp`

オペアンプ -- 三角形ボディで5ピン。

```
part OpAmp {
    pins {
        inp: input @1      // 非反転入力 (+)
        inm: input @2      // 反転入力 (-)
        out: output @3     // 出力
        vcc: power @4      // 正電源
        vee: power @5      // 負電源
    }
    symbol: op_amp
}
```

| ピン | 位置 | 説明 |
|------|------|------|
| inp  | 左上 | 非反転入力 (+) |
| inm  | 左下 | 反転入力 (-) |
| out  | 右   | 出力 |
| vcc  | 上   | 正電源 |
| vee  | 下   | 負電源 |

### `op_amp_signal`

シグナル専用のオペアンプゲート (#138)。`op_amp` と同じ右向き三角ボディだが、信号ピン 3 本 (INP/INM/OUT) のみで VCC/VEE スタブを持たない。マルチゲート IC (LM358 等) を `A + B + PWR` 構成で描画する際のシグナル側ユニットに使う。電源は専用の power-block (`op_amp_power`) ユニットに載せる。

| ピン | 位置   | 説明            |
|------|--------|-----------------|
| INP  | 左上   | 非反転入力 (+)  |
| INM  | 左下   | 反転入力 (-)    |
| OUT  | 右     | 出力            |

### `op_amp_power`

マルチユニットオペアンプ IC 用の専用電源ブロック (#138)。小さな矩形の上下に VCC と VEE が配置される。`op_amp_signal` のゲート複数と組み合わせて LM358 → `U1A + U1B + U1_PWR` のように 3 シンボルで描画するために使う。

| ピン | 位置 | 説明        |
|------|------|-------------|
| VCC  | 上   | 正電源      |
| VEE  | 下   | 負電源      |

### `crystal`

水晶発振子 -- 矩形ボディに両側のプレート。

```
part Crystal {
    params { frequency: Hertz = 16M }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: crystal
}
```

### `regulator_3pin`

3端子リニアレギュレータ（例: LM7805）。

```
part VoltageRegulator {
    params { voltage: Volt = 3.3 }
    pins {
        in: input @1
        out: output @2
        gnd: power @3
    }
    symbol: regulator_3pin
}
```

| ピン | 位置 | 説明 |
|------|------|------|
| in   | 左   | 入力 |
| out  | 右   | 出力 |
| gnd  | 下   | グランド |

## 7. パラメトリック: IC

`ic()` テンプレートは、2辺または4辺にピンを配置した矩形ICボディを生成します。ボディはピン数とラベル幅に基づいて自動サイズ調整されます。

### 構文バリエーション

```
// 2辺: 左右のピン数を明示
symbol: ic(left: 8, right: 8)

// N本のピンを2辺に自動配置
symbol: ic(pins: 16)

// M辺（2または4）に自動配置
symbol: ic(pins: 28, sides: 4)

// 4辺: 各辺のピン数を明示
symbol: ic(left: 8, right: 8, top: 4, bottom: 4)
```

### 自動サイズ調整の動作

- **ボディの高さ** は最もピン数が多い辺に合わせて調整
- **ボディの幅** は最も長いピンラベルのテキストに基づいて調整
- **ピン位置** は整数グリッド座標に配置
- **ボディの端** はハーフグリッド（0.5オフセット）上に配置され、配線がきれいに接続
- **ピンラベル** はボディ内側に表示

### DIPピン番号付け

ICピンは**反時計回りのDIP規約**に従います。

1. 左上から左下へ（左辺、上から下）
2. 右下から右上へ（右辺、下から上）

### 例: 8ピンマイコン

```
part ATtiny85 {
    pins {
        PB5: bidirectional @1
        PB3: bidirectional @2
        PB4: bidirectional @3
        GND: power @4
        PB0: bidirectional @5
        PB1: bidirectional @6
        PB2: bidirectional @7
        VCC: power @8
    }
    symbol: ic(left: 4, right: 4)
}
```

### 例: 4辺IC

```
part STM32F103 {
    pins {
        PA0: bidirectional @1
        PA1: bidirectional @2
        // ... 多数のピン
    }
    symbol: ic(left: 12, right: 12, top: 6, bottom: 6)
}
```

## 8. パラメトリック: コネクタ

`connector()` テンプレートは、各ピン位置に中空円が描画された矩形ボディを生成します。

### 構文バリエーション

```
// 片側: N本のピンを左側に配置
symbol: connector(count: 6)

// 2辺に自動配置
symbol: connector(count: 10, sides: 2)

// 2辺を明示
symbol: connector(left: 4, right: 4)
```

### ナンバリングモード

| モード | 説明 | パターン |
|--------|------|----------|
| `dip`  | DIPパターン（デフォルト） | 1..N/2 が左、残りが右 |
| `alt`  | 交互: 奇数が左、偶数が右 | 1,3,5 が左; 2,4,6 が右 |

```
// DIPナンバリング（デフォルト）
part USBConnector {
    pins {
        VBUS: power @1
        DM: bidirectional @2
        DP: bidirectional @3
        GND: power @4
    }
    symbol: connector(count: 4, numbering: "dip")
}

// 交互ナンバリング
part PinHeader {
    pins {
        p1: passive @1
        p2: passive @2
        p3: passive @3
        p4: passive @4
        p5: passive @5
        p6: passive @6
    }
    symbol: connector(count: 6, numbering: "alt")
}
```

### 例: 2x10ピンヘッダ

```
part PinHeader2x10 {
    pins {
        p1: passive @1
        p2: passive @2
        // ... p3 から p19
        p20: passive @20
    }
    symbol: connector(count: 20, sides: 2)
}
```

## 9. 電源・グランドフラグ

電源・グランドフラグは、電源ネットにラベルを付けるための特殊な1ピンシンボルです。長い配線を引かずに電源接続を示すために回路図上に配置します。

### 電源シンボル

> :bulb: **v0.3.1 から** 同一の電源／GND シンボルを複数箇所に置く場合は、`<id>: net <NetName>` の **ネットタップ** 形式（[DSL Connections — ネットタップ](DSL-Connections) を参照）が推奨です。`power.alib` の `PWR` / `GND` 等のパーツも従来通り使えますが、1つのネット宣言に紐づく複数のタップは画面上のラベルに**ネット名**を表示するので、`GND1` / `GND2` / `GND3` 風のラベル汚染を避けられます。

#### `power_flag`

T字型の電源シンボル。ピンは下側。

```
part VCC {
    pins { pin: power @1 }
    symbol: power_flag
}
```

#### `power_arrow`

下向き矢印の電源シンボル。ピンは下側。

```
part VDD {
    pins { pin: power @1 }
    symbol: power_arrow
}
```

### グランドシンボル

すべてのグランドシンボルはピンが上側にあります。

#### `gnd_flag`

信号グランド -- 幅が段階的に狭くなる3本の水平線。

```
part GND {
    pins { pin: power @1 }
    symbol: gnd_flag
}
```

#### `gnd_triangle`

シャーシグランド -- 下向きの塗りつぶし三角形。

```
part CHASSIS_GND {
    pins { pin: power @1 }
    symbol: gnd_triangle
}
```

#### `gnd_earth`

アースグランド -- 水平線と斜めハッチ線。

```
part EARTH {
    pins { pin: power @1 }
    symbol: gnd_earth
}
```

#### `gnd_protective`

保護接地 -- 円で囲まれたアースグランド。

```
part PE {
    pins { pin: power @1 }
    symbol: gnd_protective
}
```

### 接続ラベル（シグナルラベル）

接続ラベルはネット上の信号方向を示します。ネットが電気型（`input`, `output`,
`bidirectional`, `passive`）付きで宣言されると、対応するシグナルラベルシンボルが
デフォルトのフラグ形状として自動的に使われます。`nets {}` ブロック内の `symbol:`
やタップごとのオーバーライドで明示的に指定することもできます。

`stdlib/parts/signal.alib` で提供されます。

#### `signal_label_input`

ピン方向に先端が向く五角形フラグ — 入力信号を示します。

```
nets {
    Vin: input { symbol: signal_label_input }
}
```

#### `signal_label_output`

ピンと反対方向に先端が向く五角形フラグ — 出力信号を示します。

```
nets {
    Vout: output { symbol: signal_label_output }
}
```

#### `signal_label_bidir`

六角形の双方向矢印形状 — 双方向信号を示します。

```
nets {
    SDA: bidirectional { symbol: signal_label_bidir }
}
```

#### `signal_label_tristate`

ダイヤモンド形状 — トライステート信号を示します。`output` 電気型と明示的な
`symbol:` オーバーライドで使用します。

```
nets {
    DATA: output { symbol: signal_label_tristate }
}
```

#### `signal_label_passive`

矩形形状 — パッシブ/中継ラベルを示します。

```
nets {
    MID: passive { symbol: signal_label_passive }
}
```

## 10. 設計規約

### グリッド配置

- **ピン位置** は**整数グリッド**座標（0, 1, 2, ...）に配置
- **ボディの端** は**ハーフグリッド**（0.5オフセット）上に配置。ピンからの配線スタブがボディ境界できれいに終端
- **ピンスタブ長** のデフォルトは**1.0グリッド単位**（2.54 mm相当）

### ピン方向の規約

ピン方向は**内向き**（コンポーネントボディに向かう方向）として定義されます。つまり、方向の値はピンが接続するボディの辺を表し、スタブが外側に伸びる方向ではありません。

### DIPピン番号付け規約

DIP（デュアルインラインパッケージ）番号付けは**反時計回り**の規約に従います。

1. 左上から開始（ピン1）
2. 左辺を下方向にカウント
3. 右下で折り返し
4. 右辺を上方向にカウント

## 11. クイックリファレンス表

| # | テンプレート | カテゴリ | ピン数 | パラメトリック |
|---|-------------|----------|--------|---------------|
| 1 | `resistor` | 2端子 | 2 | いいえ |
| 2 | `resistor_vertical` | 2端子 | 2 | いいえ |
| 3 | `capacitor` | 2端子 | 2 | いいえ |
| 4 | `capacitor_polarized` | 2端子 | 2 | いいえ |
| 5 | `inductor` | 2端子 | 2 | いいえ |
| 6 | `fuse` | 2端子 | 2 | いいえ |
| 7 | `ferrite_bead` | 2端子 | 2 | いいえ |
| 8 | `potentiometer` | 2端子 | 3 | いいえ |
| 9 | `transformer` | 2端子 | 4 | いいえ |
| 10 | `battery` | 2端子 | 2 | いいえ |
| 11 | `diode` | ダイオード | 2 | いいえ |
| 12 | `led` | ダイオード | 2 | いいえ |
| 13 | `zener` | ダイオード | 2 | いいえ |
| 14 | `schottky` | ダイオード | 2 | いいえ |
| 15 | `tvs` | ダイオード | 2 | いいえ |
| 16 | `transistor_npn` | トランジスタ | 3 | いいえ |
| 17 | `transistor_pnp` | トランジスタ | 3 | いいえ |
| 18 | `transistor_nmos` | トランジスタ | 3 | いいえ |
| 19 | `transistor_pmos` | トランジスタ | 3 | いいえ |
| 20 | `transistor_nmos_enh` | トランジスタ | 3 | いいえ |
| 21 | `transistor_nmos_dep` | トランジスタ | 3 | いいえ |
| 22 | `transistor_pmos_enh` | トランジスタ | 3 | いいえ |
| 23 | `transistor_pmos_dep` | トランジスタ | 3 | いいえ |
| 24 | `op_amp` | 能動部品 | 5 | いいえ |
| 25 | `op_amp_signal` | 能動部品 | 3 | いいえ |
| 26 | `op_amp_power` | 能動部品 | 2 | いいえ |
| 27 | `crystal` | 能動部品 | 2 | いいえ |
| 28 | `regulator_3pin` | 能動部品 | 3 | いいえ |
| 29 | `ic(...)` | パラメトリック | N | はい |
| 30 | `connector(...)` | パラメトリック | N | はい |
| 31 | `power_flag` | 電源/グランド | 1 | いいえ |
| 32 | `power_arrow` | 電源/グランド | 1 | いいえ |
| 33 | `gnd_flag` | 電源/グランド | 1 | いいえ |
| 34 | `gnd_triangle` | 電源/グランド | 1 | いいえ |
| 35 | `gnd_earth` | 電源/グランド | 1 | いいえ |
| 36 | `gnd_protective` | 電源/グランド | 1 | いいえ |
| 37 | `signal_label_input` | 接続ラベル | 1 | いいえ |
| 38 | `signal_label_output` | 接続ラベル | 1 | いいえ |
| 39 | `signal_label_bidir` | 接続ラベル | 1 | いいえ |
| 40 | `signal_label_tristate` | 接続ラベル | 1 | いいえ |
| 41 | `signal_label_passive` | 接続ラベル | 1 | いいえ |

---

## 12. ブロック図・フローチャート記号

AELM には **ブロック図** と **フローチャート** 専用のビルトインシンボルが 29 種追加されています。これらは `block(shape: ...)` および `flow_node(shape: ...)` プリミティブから利用します — DSL 全体像は [DSL ブロック図・フロー図](ja-DSL-Block-Diagram) を参照してください。

共通の約束：

- **既定でピンレス。** このセクションに列挙されるシンボルは本体のみを描画します。唯一の例外は `antenna` で、上方向 `feed` ピンを 1 本持ちます。
- **DSL で使うシェイプ名。** ビルトインシンボル名が `block_rect` の場合、`block(shape: ...)` プリミティブには `block_` プレフィックスを付けずに指定します（`shape: rect`）。下表に両方の表記を併記しています。
- **ラベルは省略可だが推奨。** 各 `block(...)` / `flow_node(...)` は `label:` 文字列リテラルを受け取り、シェイプ内部に描画します。

### 12.1 ブロック図シンボル

抽象シェイプ・ステレオタイプ部品・信号源を合わせた 19 種。

#### 12.1.1 基本図形

6 種の基本ブロックは汎用的な幾何コンテナです。より強い意味合いのシェイプが当てはまらない場合に使います。

| シンボル名               | `shape:` 値          | 描画ボディ                          |
|--------------------------|----------------------|-------------------------------------|
| `block_rect`             | `rect`               | 矩形                                |
| `block_rounded_rect`     | `rounded_rect`       | 角丸矩形                            |
| `block_circle`           | `circle`             | 円                                  |
| `block_hexagon`          | `hexagon`            | 正六角形                            |
| `block_cloud`            | `cloud`              | 凹凸のある雲形アウトライン          |
| `block_parallelogram`    | `parallelogram`      | 斜めの平行四辺形                    |

```aelm
module Shapes {
    stereotype: block_diagram

    instances {
        A: block(shape: rect,          label: "Input")
        B: block(shape: rounded_rect,  label: "Buffer")
        C: block(shape: circle,        label: "Mixer")
        D: block(shape: hexagon,       label: "Bus")
        E: block(shape: cloud,         label: "Cloud")
        F: block(shape: parallelogram, label: "Data")
    }
}
```

#### 12.1.1-bis エッジコネクタ（`connector_edge`）

`connector_edge` は、ブロック境界に expose されたコネクタを表す簡略グリフです（[DSL ブロック＆フロー図 §2.7](ja-DSL-Block-Diagram#27-ブロック境界のコネクタconnectors-) 参照）。`block(shape: ...)` で直接インスタンス化するものではなく、`block() { connectors { } }` 内で `expose { edge:, pos: }` を持つ各 `connector(...)` に対して自動的に出力されます。

| シンボル名        | 描画内容                                                |
|------------------|--------------------------------------------------------|
| `connector_edge` | 半円のふくらみ（外向き）＋ 短い内向きタブ。信号ピンなし |

- ふくらみは expose した辺の**外側**を向き、コネクタの `tag`/`label` はブロックの**内側**に描かれます。
- グリフは配置された辺（`left` / `right` / `top` / `bottom`）に応じて回転し、接続ピン 1 本が内側を向きます。

#### 12.1.2 ステレオタイプシェイプ

UML／ネットワーク／ハードウェア図で定着した意味を持つ 9 種。

| シンボル名         | `shape:` 値        | 視覚要素                                         |
|--------------------|--------------------|--------------------------------------------------|
| `actor`            | `actor`            | 棒人間 — 外部ユーザ／エージェント                 |
| `database`         | `database`         | 横置き円筒 — データストア                         |
| `cylinder`         | `cylinder`         | 縦置き円筒 — 汎用ストレージ                        |
| `queue`            | `queue`            | 矩形＋右半円 — FIFO／キュー                        |
| `antenna`          | `antenna`          | 三角の上に放射波                                   |
| `display_monitor`  | `display_monitor`  | 角丸矩形＋台座 — ディスプレイ／HMI                 |
| `sensor`           | `sensor`           | 六角形＋センサアイコン — 物理センサ                |
| `server`           | `server`           | 矩形＋横線 — コンピュートノード                    |
| `storage_disk`     | `storage_disk`     | 円柱＋斜線 — 回転メディア                          |

`antenna` には上向きの `feed` ピンが 1 本あります。RF 給電を実ネットに接続したいときに使います：

```aelm
part RfFrontEnd {
    pins { feed: passive @1 }
    symbol: antenna
}
```

その他のステレオタイプシンボルはピンレスで、バンドルポート（[ポートバンドル](ja-DSL-Port-Bundle)）や `flow { }` エッジ経由で図に参加します。

#### 12.1.3 信号源

アナログ／RF ブロック図の上部に描かれる信号・クロック・雑音発生器 4 種。

| シンボル名          | `shape:` 値         | 視覚要素                                         |
|---------------------|---------------------|--------------------------------------------------|
| `oscillator_block`  | `oscillator_block`  | 矩形＋小さな正弦波グリフ                          |
| `signal_generator`  | `signal_generator`  | 矩形＋汎用波形グリフ                              |
| `clock_source`      | `clock_source`      | 矩形＋矩形波グリフ                                |
| `noise_source`      | `noise_source`      | 矩形＋密なランダム線グリフ                        |

```aelm
module AnalogFrontEnd {
    stereotype: block_diagram

    instances {
        XTAL:  block(shape: oscillator_block, label: "10 MHz XO")
        SWEEP: block(shape: signal_generator, label: "Sweep Gen")
        CLK:   block(shape: clock_source,     label: "Sys Clock")
        NOISE: block(shape: noise_source,     label: "Dither")
    }
}
```

ブロックシンボルを一望できるサンプルとして `examples/block_symbol_gallery.aelm` がリポジトリに同梱されています。

#### 12.1.4 機能シェイプ

アナログ／制御系ブロック図向けの暗黙ピン付きシェイプ 2 種。

| シンボル名       | `shape:` 値       | 暗黙ピン                                 | 外観                                      |
|------------------|--------------------|------------------------------------------|-------------------------------------------|
| `opamp`          | `opamp`            | `in_pos`, `in_neg`, `out`                | 右向き三角形（オペアンプ記号）             |
| `sum_junction`   | `sum_junction`     | `in_left`, `in_top`, `in_bottom`, `out`  | Σ グリフ付き小円（加算点）                 |

`opamp` は右向き三角形のボディ（4×4 グリッド単位）を描画します。3 本の暗黙ピンが自動配置されます: 左辺に `in_pos`・`in_neg`、右頂点に `out`。`ports {}` 宣言なしで `connections {}` から直接接続できます。

`sum_junction` は Σ グリフ付きの円（半径 1 グリッド単位）を描画し、四方に暗黙ピンを配置します: `in_left`・`in_top`・`in_bottom`（入力）と `out`（右、出力）。

```aelm
module FeedbackLoop {
    stereotype: block_diagram

    instances {
        SUM:  block(shape: sum_junction, label: "Σ")  place: (10, 20)
        AMP:  block(shape: opamp,        label: "G")  place: (20, 20)
        FILT: block(shape: rect,         label: "H")  place: (20, 30)
    }

    connections {
        SUM.out       -- AMP.in_pos
        AMP.out       -- FILT.in
        FILT.out      -- SUM.in_bottom
    }
}
```

#### 12.1.5 電源シェイプ

ブロック図の電源・グランドレール用の固定サイズシェイプ 2 種。各 1 本の暗黙ピンを持ちます。

| シンボル名 | `shape:` 値 | 暗黙ピン  | 外観                                   |
|-----------|-------------|----------|----------------------------------------|
| `gnd`     | `gnd`       | `top`    | 3 本の短縮水平バー付きステム（接地記号） |
| `power`   | `power`     | `bottom` | 上向きステム＋水平バー（電源記号）       |

```aelm
instances {
    VCC: block(shape: power, label: "3V3") place: (10, 5)
    GND: block(shape: gnd,   label: "GND") place: (10, 35)
}
```

### 12.2 フローチャート記号

`flow_node(shape: ...)` でインスタンス化する 10 種のフローチャートプリミティブ。すべてピンレスで、`flow { A -> B }` エッジで接続します（[DSL ブロック図・フロー図 §3](ja-DSL-Block-Diagram#3-flow_node-プリミティブと-flow--ブロック)）。

#### 12.2.1 終端

| シンボル名   | `shape:` 値 | 視覚要素                              |
|--------------|-------------|---------------------------------------|
| `flow_start` | `start`     | 塗りつぶし「スタジアム」 — 開始        |
| `flow_end`   | `end`       | アウトライン「スタジアム」 — 終了      |

#### 12.2.2 処理と分岐

| シンボル名         | `shape:` 値     | 意味                                                          |
|--------------------|-----------------|---------------------------------------------------------------|
| `flow_process`     | `process`       | 矩形 — 通常のアクション／処理                                   |
| `flow_decision`    | `decision`      | 菱形 — 条件分岐（通常 `->{yes}` / `->{no}` とセット）           |
| `flow_io`          | `io`            | 平行四辺形 — 入出力                                            |
| `flow_subprocess`  | `subprocess`    | 内側縦線付き矩形 — 事前定義サブルーチン                        |
| `flow_connector`   | `connector`     | 小円 — ページオフ／ページ間コネクタ                            |
| `flow_document`    | `document`      | 下辺波形矩形 — ドキュメント／レポート出力                      |
| `flow_delay`       | `delay`         | D 形 — 時間遅延                                                |
| `flow_manual`      | `manual`        | 上底短の台形 — 手動操作                                        |

エンドツーエンドの例（`examples/flow-chart-power-on.aelm` にも同梱）：

```aelm
module PowerOnFlow {
    stereotype: flow_chart

    instances {
        START:    flow_node(shape: start,      label: "Power On")
        SELFTEST: flow_node(shape: process,    label: "Self-Test")
        OK:       flow_node(shape: decision,   label: "Pass?")
        LOAD:     flow_node(shape: subprocess, label: "Load Firmware")
        LOGERR:   flow_node(shape: document,   label: "Log Error")
        WAIT:     flow_node(shape: delay,      label: "Wait 5s")
        RUN:      flow_node(shape: io,         label: "Run User App")
        DONE:     flow_node(shape: end,        label: "Done")
    }

    flow {
        START -> SELFTEST -> OK
        OK ->{yes} LOAD -> RUN -> DONE
        OK ->{no}  LOGERR -> WAIT -> SELFTEST
    }
}
```

### 12.3 診断

ブロック用シェイプを `flow_node()` で指定（あるいはその逆）、または `shape:` の省略は `E_BD_003` / `E_BD_004` を発生させます（[DSL ブロック図・フロー図 §6](ja-DSL-Block-Diagram#6-診断e_bd_001--e_bd_004)）。

### 12.4 関連リンク

- [DSL ブロック図・フロー図](ja-DSL-Block-Diagram) — `block()` / `flow_node()` の DSL 構文
- [ポートバンドル](ja-DSL-Port-Bundle) — `block()` スタブにバンドルポートでピンを足す方法
- [回路パターン](ja-Circuit-Patterns) — 実行可能なブロック図・フローチャートパターン
- [カスタムシンボル記述](ja-Symbol-Authoring) — 自前ブロックシェイプの追加方法

## 13. Phase 4.5 stdlib 追加分

以下の 32 テンプレートは Aelm 0.2.0 で追加された。計測機器 (#158)、理想電源 (#157)、理想素子 / トランスデューサ / アンテナ (#159) をカバーする。すべて整数グリッドにピン先端を着地させ、回転対応のラベルアンカーを持つ。動作確認ギャラリー: `examples/measurement-gallery.aelm` / `examples/sources-gallery.aelm` / `examples/transducer-gallery.aelm`。


### 13.1 計測機器 (#158)

回路を非侵襲で観測する 5 テンプレート。

#### `voltmeter`

中央に `V` の付いた円。被測定素子と並列に挿入する 2 端子。

| ピン | 位置 | 役割 |
|-----|------|------|
| `p1` | 左 | プローブ入力 |
| `p2` | 右 | プローブ入力 |

#### `ammeter`

中央に `A` の付いた円。電流経路に直列に挿入する 2 端子。

| ピン | 位置 | 役割 |
|-----|------|------|
| `p1` | 左 | 直列入力 |
| `p2` | 右 | 直列出力 |

#### `ohmmeter`

中央に `Ω` の付いた円。抵抗計測用の 2 端子。

| ピン | 位置 | 役割 |
|-----|------|------|
| `p1` | 左 | プローブ |
| `p2` | 右 | プローブ |

#### `oscilloscope_probe`

塗り潰し三角の先端 + GND クリップを持つ非対称プローブ形状。

| ピン | 位置 | 役割 |
|-----|------|------|
| `tip` | 上端 | 信号入力 |
| `gnd` | 側面 | GND クリップ |

#### `test_point`

ボード上の計測アクセス点を示す塗り潰し丸点 1 端子。

| ピン | 位置 | 役割 |
|-----|------|------|
| `probe` | 下 | 計測アクセス |

#### `dmm`

LCD ディスプレイ付きの矩形ボディで描く卓上型デジタルマルチメータ。教科書的な円＋`V` の `voltmeter` と異なり「実機のベンチトップ計測器」を表現したいチュートリアル回路向け。底面の左右に 2 端子、それぞれ `+` / `−` のジャックラベルが描画されるので極性が一目で分かる。

| ピン | 位置 | 役割 |
|-----|------|------|
| `hi` | 底面左（`+` ジャック） | 信号プローブ（V / Ω） |
| `lo` | 底面右（`−` ジャック） | コモン（COM / GND） |


### 13.2 独立電源 (#157)

DC / AC × 電圧 / 電流の 4 種独立電源。

#### `voltage_source_dc`

`+` / `−` マーカー付きの円で表す独立 DC 電圧源。

| ピン | 位置 | 役割 |
|-----|------|------|
| `p_pos` | 上 (+) | 正端子 |
| `p_neg` | 下 (−) | 負端子 |

#### `voltage_source_ac`

正弦波を内側に描いた円で表す独立 AC 電圧源。

| ピン | 位置 | 役割 |
|-----|------|------|
| `p1` | 上 | 端子 1 |
| `p2` | 下 | 端子 2 |

#### `current_source_dc`

中央に上向き塗り潰し矢印を持つ円で表す独立 DC 電流源。

| ピン | 位置 | 役割 |
|-----|------|------|
| `p_in` | 下 (尾) | 電流入力 |
| `p_out` | 上 (頭) | 電流出力 |

#### `current_source_ac`

正弦波 + 小さな方向矢印を併せ持つ円で表す独立 AC 電流源。

| ピン | 位置 | 役割 |
|-----|------|------|
| `p_in` | 下 | 電流入力 |
| `p_out` | 上 | 電流出力 |


### 13.3 従属 (制御) 電源 (#157)

中央に `V` または `I` グリフを持つ菱形の 4 端子従属源 4 種。

#### `vcvs`

中央に `V` の菱形 — 電圧制御電圧源 (VCVS)。制御 2 端子 + 出力 2 端子。

| ピン | 位置 | 役割 |
|-----|------|------|
| `ctrl_p` | 左上 | 制御 + |
| `ctrl_n` | 左下 | 制御 − |
| `out_p` | 右上 | 出力 + |
| `out_n` | 右下 | 出力 − |

#### `vccs`

中央に `I` の菱形 — 電圧制御電流源 (VCCS)。

| ピン | 位置 | 役割 |
|-----|------|------|
| `ctrl_p` | 左上 | 制御 + |
| `ctrl_n` | 左下 | 制御 − |
| `out_p` | 右上 | 出力 + |
| `out_n` | 右下 | 出力 − |

#### `ccvs`

中央に `V` の菱形 — 電流制御電圧源 (CCVS)。

| ピン | 位置 | 役割 |
|-----|------|------|
| `ctrl_p` | 左上 | 制御 + |
| `ctrl_n` | 左下 | 制御 − |
| `out_p` | 右上 | 出力 + |
| `out_n` | 右下 | 出力 − |

#### `cccs`

中央に `I` の菱形 — 電流制御電流源 (CCCS)。

| ピン | 位置 | 役割 |
|-----|------|------|
| `ctrl_p` | 左上 | 制御 + |
| `ctrl_n` | 左下 | 制御 − |
| `out_p` | 右上 | 出力 + |
| `out_n` | 右下 | 出力 − |


### 13.4 スイッチ / リレー (#159)

機械式スイッチとリレーコイル + 接点ペア。

#### `switch_spst`

単極単投スイッチ (SPST)。2 つの接点ドットの間に開いたアーム。

| ピン | 位置 | 役割 |
|-----|------|------|
| `p1` | 左 | ポール |
| `p2` | 右 | スロー |

#### `switch_spdt`

単極双投スイッチ (SPDT)。共通端子から NO / NC のどちらかへ。

| ピン | 位置 | 役割 |
|-----|------|------|
| `common` | 左 | 共通ポール |
| `no` | 右上 | 常開 |
| `nc` | 右下 | 常閉 |

#### `switch_dpdt`

双極双投スイッチ (DPDT)。連動を示す破線で結ばれた SPDT 2 デッキ構成。

| ピン | 位置 | 役割 |
|-----|------|------|
| `a_common` | 左上 | デッキ A 共通 |
| `a_no` | 右上 | デッキ A NO |
| `a_nc` | 右 (中段) | デッキ A NC |
| `b_common` | 左下 | デッキ B 共通 |
| `b_no` | 右 (中下段) | デッキ B NO |
| `b_nc` | 右下 | デッキ B NC |

#### `relay_coil`

ハッチング付き矩形 — リレーのコイル側。

| ピン | 位置 | 役割 |
|-----|------|------|
| `a` | 上 | コイル端子 |
| `b` | 下 | コイル端子 |

#### `relay_contact`

コイル連動を示すマーカー付きの SPDT 形接点。

| ピン | 位置 | 役割 |
|-----|------|------|
| `common` | 左 | 共通ポール |
| `no` | 右上 | 常開 |
| `nc` | 右下 | 常閉 |


### 13.5 光学 (#159)

フォトダイオード / フォトトランジスタ / 4 端子オプトカプラ。

#### `photodiode`

ダイオード三角 + カソードバー + 入射光を示す矢印 2 本。

| ピン | 位置 | 役割 |
|-----|------|------|
| `a` | 左 | アノード |
| `k` | 右 | カソード |

#### `phototransistor`

NPN 形状でベース外部端子なし — 光がベース電流を代行。内部のベースバーに向かう入射光矢印 2 本。

| ピン | 位置 | 役割 |
|-----|------|------|
| `c` | 上 | コレクタ |
| `e` | 下 | エミッタ |

#### `optocoupler`

4 × 3 の絶縁箱の中に左 LED / 右フォトトランジスタ。水平光矢印で結合。

| ピン | 位置 | 役割 |
|-----|------|------|
| `a` | 左上 | LED アノード |
| `k` | 左下 | LED カソード |
| `c` | 右上 | BJT コレクタ |
| `e` | 右下 | BJT エミッタ |


### 13.6 熱 (#159)

NTC / PTC サーミスタ + 熱電対接合点。

#### `thermistor_ntc`

抵抗本体に斜線矢印 + `−t°` 注釈 — 負の温度係数サーミスタ。

| ピン | 位置 | 役割 |
|-----|------|------|
| `p1` | 左 | 端子 |
| `p2` | 右 | 端子 |

#### `thermistor_ptc`

抵抗本体に斜線矢印 + `+t°` 注釈 — 正の温度係数サーミスタ。

| ピン | 位置 | 役割 |
|-----|------|------|
| `p1` | 左 | 端子 |
| `p2` | 右 | 端子 |

#### `thermocouple`

接合点 (bead) で交わる 2 本の異種金属ワイヤ。左向き 1 グリッド V 字。

| ピン | 位置 | 役割 |
|-----|------|------|
| `p1` | 左上 | ワイヤ A |
| `p2` | 左下 | ワイヤ B |


### 13.7 電気機械・音響トランスデューサ (#159)

モータ / スピーカ / ブザー / マイク。

#### `motor_dc`

中央に `M` の円 + 下部に DC バー 2 本 — DC モータ。

| ピン | 位置 | 役割 |
|-----|------|------|
| `p1` | 左 | 端子 |
| `p2` | 右 | 端子 |

#### `motor_ac`

中央に `M` の円 + 下部に正弦波 — AC モータ。

| ピン | 位置 | 役割 |
|-----|------|------|
| `p1` | 左 | 端子 |
| `p2` | 右 | 端子 |

#### `speaker`

矩形 + ホーン形状 — スピーカ / ドライバ。

| ピン | 位置 | 役割 |
|-----|------|------|
| `p1` | 左 | ボイスコイル端子 |
| `p2` | 右 | ボイスコイル端子 |

#### `buzzer`

半円ベル殻 + 底辺 — パッシブピエゾブザー。

| ピン | 位置 | 役割 |
|-----|------|------|
| `p1` | 左 | 駆動端子 |
| `p2` | 右 | 駆動端子 |

#### `microphone`

縦のダイヤフラムバーを内包した円。

| ピン | 位置 | 役割 |
|-----|------|------|
| `p1` | 左 | 素子端子 |
| `p2` | 右 | 素子端子 |


### 13.8 アンテナ (#159)

回路図レベルのアンテナ (ブロック図の `antenna` ステレオタイプとは別物)。

#### `antenna_monopole`

上端に放射先端を示す小バー + 下端単一フィード — 縦マスト型モノポール。

| ピン | 位置 | 役割 |
|-----|------|------|
| `feed` | 下端 | 単一フィード |

#### `antenna_dipole`

中央のバランスフィードギャップで分離された左右アーム — ダイポール。

| ピン | 位置 | 役割 |
|-----|------|------|
| `feed_p` | 左下 | 平衡フィード + |
| `feed_n` | 右下 | 平衡フィード − |

#### `antenna_loop`

閉ループの円形導体 + 下端 2 端子フィード — ループアンテナ。

| ピン | 位置 | 役割 |
|-----|------|------|
| `p1` | 左下 | フィード端子 |
| `p2` | 右下 | フィード端子 |

