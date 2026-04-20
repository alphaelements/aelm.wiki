> 📖 [English version](en-Stdlib-Symbols)

# シンボルテンプレートカタログ

## 1. 概要

シンボルテンプレートは、回路図上の電子部品の**グラフィカルな表現**を定義します。各テンプレートは以下を指定します。

- **ボディ形状** -- コンポーネントの外形（矩形、三角形、ジグザグなど）
- **ピン位置** -- 接続スタブの配置位置（整数グリッド上）
- **ピンラベル** -- 各ピンの横に表示される名前

Aelmは、受動部品、半導体、能動デバイス、パラメトリックIC/コネクタ、電源/グランドフラグをカバーする**35個の組み込みシンボルテンプレート**を提供しています。

> **シンボルとパーツの違い** — シンボルは「図形」だけ。[パーツ](ja-DSL-Part-Definition) はシンボルを*参照する*名前付き部品で、ピン名・フットプリント・パラメータといった電気的情報を追加する。[stdlib のパーツ](ja-Stdlib-Parts)（`Resistor`、`OpAmp` など）は、ビルトインシンボル（`resistor`、`op_amp`）を選んでピンとフットプリントを宣言した薄いラッパーに過ぎない。ビルトインシンボルは Aelm バイナリに焼き込まれており、`use` 文なしで常に使える。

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

---

## ブロック図シンボル（Phase 4.5-G、Issue #163）

ブロック図／フロー図向けに追加されたビルトインシンボル群。正式な解説は Phase 4.5-J（#166）で記載する。`antenna` のみ給電ピン 1 本、それ以外はすべてピンなし。

### 基本図形（BD-SYM-011）

- `block_rect` — 矩形
- `block_rounded_rect` — 角丸矩形
- `block_circle` — 円
- `block_hexagon` — 六角形
- `block_cloud` — 雲形
- `block_parallelogram` — 平行四辺形

### ステレオタイプ（BD-SYM-013）

- `actor` — 棒人間
- `database` — 横置き円筒
- `cylinder` — 縦置き円筒
- `queue` — 矩形+右半円
- `antenna` — 三角+波形（`feed` ピン 1 本、上方向）
- `display_monitor` — 角丸矩形+台座
- `sensor` — 六角形+センサアイコン
- `server` — 矩形+横線
- `storage_disk` — 円柱+斜線

### 信号源（BD-SYM-014）

- `oscillator_block`
- `signal_generator`
- `clock_source`
- `noise_source`

---

## フローチャート記号（Phase 4.5-H, Issue #164）

`FOO: flow_node(shape: ...)` と `flow { A -> B }` エッジから駆動される 10 種のフローチャート記号。すべてピンなし。正式な解説は Phase 4.5-J（#166）で記載する。

### 終端（BD-SYM-012）

- `flow_start` — 開始スタジアム
- `flow_end` — 終了スタジアム

### 処理（BD-SYM-012）

- `flow_process` — 矩形
- `flow_decision` — 菱形
- `flow_io` — 平行四辺形
- `flow_subprocess` — 内側縦線付き矩形
- `flow_connector` — 小円
- `flow_document` — 下辺波形矩形
- `flow_delay` — D 形
- `flow_manual` — 上底短の台形
