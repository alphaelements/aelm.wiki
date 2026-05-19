# 標準ライブラリ パーツカタログ

> [English version](en-Stdlib-Parts)

## 概要

AELM 標準ライブラリ (`stdlib/`) は、5つのカテゴリファイルに分類された42個の再利用可能な電子部品定義を提供します。受動部品、半導体、IC、コネクタ、電源・グラウンドシンボルを網羅しており、一般的な回路記述に必要な部品が揃っています。

> **パーツとビルトインシンボルの違い** — stdlib の各パーツは、形状として [ビルトインシンボル](ja-Stdlib-Symbols) を選び、その上にピン名・フットプリント・メタデータといった電気的契約を重ねた薄いラッパーに過ぎない。たとえば stdlib の `Resistor` はビルトイン `resistor` シンボルを使い、`p1`/`p2` を passive ピンとして宣言しているだけ。`use std::passive::Resistor` を書かずに、自分で `part` を定義して同じビルトインを参照することもできる（ビルトインは `use` 文なしで常に利用可能）。stdlib のパーツは、この定型的な宣言を書き直さずに済ませるための共通化である。

`use` 文に `std::` プレフィックスを付けてインポートします:

```
use std::category::PartName
```

## インポート構文

単一パーツのインポート:

```
use std::passive::Resistor
```

同一カテゴリから複数パーツをインポート:

```
use std::passive::{Resistor, Capacitor, Inductor}
```

複数カテゴリからのインポート:

```
use std::passive::{Resistor, Capacitor}
use std::semiconductor::{LED, NPN}
use std::power::{VCC, GND}
```

---

## 受動部品 (`passive.alib`)

### Resistor (抵抗)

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
    footprints {
        default: "0603"
        alternatives: ["0402", "0805", "1206", "2512"]
    }
}
```

**ピン配置**

| ピン | 方向    | 位置 |
|------|---------|------|
| `p1` | passive | @1   |
| `p2` | passive | @2   |

**フットプリント**

| パッケージ | 説明                |
|------------|---------------------|
| 0603       | デフォルト、0.6x0.3 mm |
| 0402       | 小型                |
| 0805       | 標準                |
| 1206       | 電力用              |
| 2512       | 高電力用            |

**使用例**

```
use std::passive::Resistor
use std::power::{VCC, GND}

module voltage_divider {
    instances {
        R1: Resistor(value: 10k)
        R2: Resistor(value: 4.7k)
        PWR: VCC
        GND0: GND
    }
    connections {
        PWR.pin -- R1.p1
        R1.p2 -- R2.p1
        R2.p2 -- GND0.pin
    }
}
```

---

### Capacitor (コンデンサ)

```
part Capacitor {
    params {
        value: Farad = 100n
    }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: capacitor
    footprints {
        default: "0603"
        alternatives: ["0402", "0805", "1206"]
    }
}
```

**ピン配置**

| ピン | 方向    | 位置 |
|------|---------|------|
| `p1` | passive | @1   |
| `p2` | passive | @2   |

**フットプリント**

| パッケージ | 説明                |
|------------|---------------------|
| 0603       | デフォルト、0.6x0.3 mm |
| 0402       | 小型                |
| 0805       | 標準                |
| 1206       | 電力用              |

**使用例**

```
use std::passive::Capacitor
use std::power::{VCC, GND}

module bypass_cap {
    instances {
        C1: Capacitor(value: 100n)
        PWR: VCC
        GND0: GND
    }
    connections {
        PWR.pin -- C1.p1
        C1.p2 -- GND0.pin
    }
}
```

---

### Inductor (インダクタ)

```
part Inductor {
    params {
        value: Henry = 10u
    }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: inductor
    footprints {
        default: "0603"
        alternatives: ["0805", "1008", "1210"]
    }
}
```

**ピン配置**

| ピン | 方向    | 位置 |
|------|---------|------|
| `p1` | passive | @1   |
| `p2` | passive | @2   |

**フットプリント**

| パッケージ | 説明             |
|------------|------------------|
| 0603       | デフォルト、0.6x0.3 mm |
| 0805       | 標準             |
| 1008       | 中電力用         |
| 1210       | 大電流用         |

**使用例**

```
use std::passive::{Inductor, Capacitor}

module lc_filter {
    instances {
        L1: Inductor(value: 10u)
        C1: Capacitor(value: 100n)
    }
    connections {
        L1.p2 -- C1.p1
    }
}
```

---

### ResistorV (縦置き抵抗)

```
part ResistorV {
    params {
        value: Ohm = 10k
    }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: resistor_vertical
    footprints {
        default: "0603"
        alternatives: ["0402", "0805", "1206"]
    }
}
```

**ピン配置**

| ピン | 方向    | 位置 |
|------|---------|------|
| `p1` | passive | @1   |
| `p2` | passive | @2   |

**フットプリント**

| パッケージ | 説明                |
|------------|---------------------|
| 0603       | デフォルト、0.6x0.3 mm |
| 0402       | 小型                |
| 0805       | 標準                |
| 1206       | 電力用              |

**使用例**

```
use std::passive::ResistorV

module vertical_pullup {
    instances {
        R1: ResistorV(value: 10k)
    }
}
```

---

### CapacitorP (極性付きコンデンサ)

```
part CapacitorP {
    params {
        value: Farad = 47u
    }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: capacitor_polarized
    footprints {
        default: "0603"
        alternatives: ["0402", "0805", "1206"]
    }
}
```

**ピン配置**

| ピン | 方向    | 位置 | 説明         |
|------|---------|------|--------------|
| `p1` | passive | @1   | + (アノード) |
| `p2` | passive | @2   | − (カソード) |

**フットプリント**

| パッケージ | 説明                |
|------------|---------------------|
| 0603       | デフォルト、0.6x0.3 mm |
| 0402       | 小型                |
| 0805       | 標準                |
| 1206       | 電力用              |

**使用例**

```
use std::passive::CapacitorP
use std::power::{VCC, GND}

module bulk_cap {
    instances {
        C1: CapacitorP(value: 100u)
        PWR: VCC
        GND0: GND
    }
    connections {
        PWR.pin -- C1.p1
        C1.p2 -- GND0.pin
    }
}
```

---

### Fuse (ヒューズ)

```
part Fuse {
    params {
        rating: Ampere = 1
    }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: fuse
    footprints {
        default: "1206FF"
        alternatives: ["0805FF", "2410FF"]
    }
}
```

**ピン配置**

| ピン | 方向    | 位置 |
|------|---------|------|
| `p1` | passive | @1   |
| `p2` | passive | @2   |

**フットプリント**

| パッケージ | 説明             |
|------------|------------------|
| 1206FF     | デフォルト、ヒューズ用 1206 |
| 0805FF     | 小型ヒューズ     |
| 2410FF     | 大電流ヒューズ   |

**使用例**

```
use std::passive::Fuse

module fused_input {
    instances {
        F1: Fuse(rating: 500m)
    }
}
```

---

### FerriteBead (フェライトビーズ)

```
part FerriteBead {
    params {
        impedance: Ohm = 60
    }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: ferrite_bead
    footprints {
        default: "0603"
        alternatives: ["0402", "0805"]
    }
}
```

**ピン配置**

| ピン | 方向    | 位置 |
|------|---------|------|
| `p1` | passive | @1   |
| `p2` | passive | @2   |

**フットプリント**

| パッケージ | 説明                |
|------------|---------------------|
| 0603       | デフォルト、0.6x0.3 mm |
| 0402       | 小型                |
| 0805       | 標準                |

**使用例**

```
use std::passive::FerriteBead
use std::power::{VCC, GND}

module emi_filter {
    instances {
        FB1: FerriteBead(impedance: 600)
        PWR: VCC
        GND0: GND
    }
    connections {
        PWR.pin -- FB1.p1
        FB1.p2 -- GND0.pin
    }
}
```

---

### Potentiometer (ポテンショメータ)

```
part Potentiometer {
    params {
        value: Ohm = 10k
    }
    pins {
        p1: passive @1
        p2: passive @2
        wiper: passive @3
    }
    symbol: potentiometer
    footprints {
        default: "3386P"
        alternatives: ["3296W", "RK09L"]
    }
}
```

**ピン配置**

| ピン    | 方向    | 位置 | 説明           |
|---------|---------|------|----------------|
| `p1`    | passive | @1   | 抵抗体端子 1   |
| `p2`    | passive | @2   | 抵抗体端子 2   |
| `wiper` | passive | @3   | ワイパー (可変点) |

**フットプリント**

| パッケージ | 説明           |
|------------|----------------|
| 3386P      | デフォルト、トリマ |
| 3296W      | 精密トリマ     |
| RK09L      | パネル取付用   |

**使用例**

```
use std::passive::Potentiometer

module volume_control {
    instances {
        POT1: Potentiometer(value: 10k)
    }
    connections {
        POT1.wiper -- output_net
    }
}
```

---

### Transformer (トランス)

```
part Transformer {
    params {
        ratio: Float = 1.0
    }
    pins {
        pri1: passive @1
        pri2: passive @2
        sec1: passive @3
        sec2: passive @4
    }
    symbol: transformer
    footprints {
        default: "EE16"
        alternatives: ["EE13", "EE19"]
    }
}
```

**ピン配置**

| ピン   | 方向    | 位置 | 説明       |
|--------|---------|------|------------|
| `pri1` | passive | @1   | 1次巻線 1  |
| `pri2` | passive | @2   | 1次巻線 2  |
| `sec1` | passive | @3   | 2次巻線 1  |
| `sec2` | passive | @4   | 2次巻線 2  |

**フットプリント**

| パッケージ | 説明           |
|------------|----------------|
| EE16       | デフォルト、EE16 コア |
| EE13       | 小型           |
| EE19       | 中型           |

**使用例**

```
use std::passive::Transformer

module isolation_tx {
    instances {
        T1: Transformer(ratio: 1.0)
    }
    connections {
        T1.pri1 -- vin_pos
        T1.pri2 -- vin_neg
        T1.sec1 -- vout_pos
        T1.sec2 -- vout_neg
    }
}
```

---

### Battery (電池)

```
part Battery {
    params {
        voltage: Volt = 1.5
    }
    pins {
        plus: passive @1
        minus: passive @2
    }
    symbol: battery
    footprints {
        default: "CR2032"
        alternatives: ["AA", "AAA"]
    }
}
```

**ピン配置**

| ピン    | 方向    | 位置 | 説明 |
|---------|---------|------|------|
| `plus`  | passive | @1   | 正極 |
| `minus` | passive | @2   | 負極 |

**フットプリント**

| パッケージ | 説明               |
|------------|--------------------|
| CR2032     | デフォルト、コイン電池 |
| AA         | 単3電池             |
| AAA        | 単4電池             |

**使用例**

```
use std::passive::Battery
use std::power::GND

module battery_supply {
    instances {
        BAT1: Battery(voltage: 3.0)
        GND0: GND
    }
    connections {
        BAT1.minus -- GND0.pin
    }
}
```

---

### VoltageSourceDC — 直流電圧源（シミュレーション用）

```
part VoltageSourceDC {
    params { voltage: Volt = 5.0 }
    pins { p1: passive @1   p2: passive @2 }
    symbol: voltage_source_dc
}
```

| ピン | 方向    | 役割         |
|------|---------|--------------|
| `p1` | passive | 正端子 (+)   |
| `p2` | passive | 負端子 (−)   |

### VoltageSourceAC — 交流電圧源（シミュレーション用）

```
part VoltageSourceAC {
    params { voltage: Volt = 5.0   frequency: Hertz = 60 }
    pins { p1: passive @1   p2: passive @2 }
    symbol: voltage_source_ac
}
```

### CurrentSourceDC — 直流電流源（シミュレーション用）

```
part CurrentSourceDC {
    params { current: Ampere = 1 }
    pins { p1: passive @1   p2: passive @2 }
    symbol: current_source_dc
}
```

### CurrentSourceAC — 交流電流源（シミュレーション用）

```
part CurrentSourceAC {
    params { current: Ampere = 1   frequency: Hertz = 60 }
    pins { p1: passive @1   p2: passive @2 }
    symbol: current_source_ac
}
```

> SPICE スタイルの従属電源 (VCVS, VCCS, CCVS, CCCS) は `sources.alib` を使う [独立・従属電源セクション](#独立従属電源-158----stdlibpartssourcesalib) を参照。

---

## 半導体部品 (`semiconductor.alib`)

### Diode (ダイオード)

```
part Diode {
    pins {
        a: passive @1
        k: passive @2
    }
    symbol: diode
    footprints {
        default: "SOD-323"
        alternatives: ["SOD-123", "SMA", "SMB"]
    }
}
```

**ピン配置**

| ピン | 方向    | 位置 | 説明     |
|------|---------|------|----------|
| `a`  | passive | @1   | アノード |
| `k`  | passive | @2   | カソード |

**フットプリント**

| パッケージ | 説明           |
|------------|----------------|
| SOD-323    | デフォルト、小型 |
| SOD-123    | スモールアウトライン |
| SMA        | 標準           |
| SMB        | 高電力用       |

**使用例**

```
use std::semiconductor::Diode

module rectifier {
    instances {
        D1: Diode
    }
    connections {
        D1.a -- input
        D1.k -- output
    }
}
```

---

### LED (発光ダイオード)

```
part LED {
    pins {
        a: passive @1
        k: passive @2
    }
    symbol: led
    footprints {
        default: "0603"
        alternatives: ["0805", "1206"]
    }
}
```

**ピン配置**

| ピン | 方向    | 位置 | 説明     |
|------|---------|------|----------|
| `a`  | passive | @1   | アノード |
| `k`  | passive | @2   | カソード |

**使用例**

```
use std::semiconductor::LED
use std::passive::Resistor
use std::power::{VCC, GND}

module led_circuit {
    instances {
        LED1: LED
        R1: Resistor(value: 330)
        PWR: VCC
        GND0: GND
    }
    connections {
        PWR.pin -- R1.p1
        R1.p2 -- LED1.a
        LED1.k -- GND0.pin
    }
}
```

---

### Zener (ツェナーダイオード)

```
part Zener {
    params {
        voltage: Volt = 3.3
    }
    pins {
        a: passive @1
        k: passive @2
    }
    symbol: zener
    footprints {
        default: "SOD-323"
        alternatives: ["SOD-123", "SMA"]
    }
}
```

**ピン配置**

| ピン | 方向    | 位置 | 説明     |
|------|---------|------|----------|
| `a`  | passive | @1   | アノード |
| `k`  | passive | @2   | カソード |

**使用例**

```
use std::semiconductor::Zener
use std::passive::Resistor
use std::power::{VCC, GND}

module zener_regulator {
    instances {
        D1: Zener(voltage: 3.3)
        R1: Resistor(value: 1k)
        PWR: VCC
        GND0: GND
    }
    connections {
        PWR.pin -- R1.p1
        R1.p2 -- D1.k
        D1.a -- GND0.pin
    }
}
```

---

### NPN (NPNトランジスタ)

```
part NPN {
    pins {
        b: input @1
        c: output @2
        e: passive @3
    }
    symbol: transistor_npn
    footprints {
        default: "SOT-23"
        alternatives: ["SOT-223", "TO-92"]
    }
}
```

**ピン配置**

| ピン | 方向   | 位置 | 説明       |
|------|--------|------|------------|
| `b`  | input  | @1   | ベース     |
| `c`  | output | @2   | コレクタ   |
| `e`  | passive| @3   | エミッタ   |

**使用例**

```
use std::semiconductor::NPN
use std::passive::Resistor
use std::power::{VCC, GND}

module npn_switch {
    instances {
        Q1: NPN
        RB: Resistor(value: 10k)
        RC: Resistor(value: 1k)
        PWR: VCC
        GND0: GND
    }
    connections {
        RB.p2 -- Q1.b
        PWR.pin -- RC.p1
        RC.p2 -- Q1.c
        Q1.e -- GND0.pin
    }
}
```

---

### PNP (PNPトランジスタ)

```
part PNP {
    pins {
        b: input @1
        c: output @2
        e: passive @3
    }
    symbol: transistor_pnp
    footprints {
        default: "SOT-23"
        alternatives: ["SOT-223", "TO-92"]
    }
}
```

**ピン配置**

| ピン | 方向   | 位置 | 説明       |
|------|--------|------|------------|
| `b`  | input  | @1   | ベース     |
| `c`  | output | @2   | コレクタ   |
| `e`  | passive| @3   | エミッタ   |

**使用例**

```
use std::semiconductor::PNP
use std::passive::Resistor
use std::power::{VCC, GND}

module pnp_switch {
    instances {
        Q1: PNP
        RB: Resistor(value: 10k)
        RC: Resistor(value: 1k)
        PWR: VCC
        GND0: GND
    }
    connections {
        PWR.pin -- Q1.e
        RB.p2 -- Q1.b
        Q1.c -- RC.p1
        RC.p2 -- GND0.pin
    }
}
```

---

### NMOS (NチャネルMOSFET)

```
part NMOS {
    pins {
        g: input @1
        d: output @2
        s: passive @3
    }
    symbol: transistor_nmos
    footprints {
        default: "SOT-23"
        alternatives: ["SOT-223", "DPAK"]
    }
}
```

**ピン配置**

| ピン | 方向   | 位置 | 説明     |
|------|--------|------|----------|
| `g`  | input  | @1   | ゲート   |
| `d`  | output | @2   | ドレイン |
| `s`  | passive| @3   | ソース   |

**使用例**

```
use std::semiconductor::NMOS
use std::passive::Resistor
use std::power::{VCC, GND}

module nmos_switch {
    instances {
        M1: NMOS
        RD: Resistor(value: 1k)
        PWR: VCC
        GND0: GND
    }
    connections {
        PWR.pin -- RD.p1
        RD.p2 -- M1.d
        M1.s -- GND0.pin
    }
}
```

---

### PMOS (PチャネルMOSFET)

```
part PMOS {
    pins {
        g: input @1
        d: output @2
        s: passive @3
    }
    symbol: transistor_pmos
    footprints {
        default: "SOT-23"
        alternatives: ["SOT-223", "DPAK"]
    }
}
```

**ピン配置**

| ピン | 方向   | 位置 | 説明     |
|------|--------|------|----------|
| `g`  | input  | @1   | ゲート   |
| `d`  | output | @2   | ドレイン |
| `s`  | passive| @3   | ソース   |

**使用例**

```
use std::semiconductor::PMOS
use std::passive::Resistor
use std::power::{VCC, GND}

module pmos_switch {
    instances {
        M1: PMOS
        RD: Resistor(value: 1k)
        PWR: VCC
        GND0: GND
    }
    connections {
        PWR.pin -- M1.s
        RD.p1 -- M1.d
        RD.p2 -- GND0.pin
    }
}
```

---

### Schottky (ショットキーダイオード)

```
part Schottky {
    pins {
        a: passive @1
        k: passive @2
    }
    symbol: schottky
    footprints {
        default: "SOD-323"
        alternatives: ["SOD-123", "SMA"]
    }
}
```

**ピン配置**

| ピン | 方向    | 位置 | 説明     |
|------|---------|------|----------|
| `a`  | passive | @1   | アノード |
| `k`  | passive | @2   | カソード |

**使用例**

```
use std::semiconductor::Schottky

module rectifier {
    instances {
        D1: Schottky
    }
}
```

---

### TVS (過電圧保護ダイオード)

```
part TVS {
    params {
        voltage: Volt = 5.0
    }
    pins {
        a: passive @1
        k: passive @2
    }
    symbol: tvs
    footprints {
        default: "SOD-323"
        alternatives: ["SMA", "SMB"]
    }
}
```

**ピン配置**

| ピン | 方向    | 位置 | 説明     |
|------|---------|------|----------|
| `a`  | passive | @1   | アノード |
| `k`  | passive | @2   | カソード |

**使用例**

```
use std::semiconductor::TVS

module esd_protection {
    instances {
        D1: TVS(voltage: 5.0)
    }
}
```

---

### Crystal (水晶振動子)

```
part Crystal {
    params {
        frequency: Hertz = 16M
    }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: crystal
    footprints {
        default: "HC-49"
        alternatives: ["SMD-3225", "SMD-5032"]
    }
}
```

**ピン配置**

| ピン | 方向    | 位置 |
|------|---------|------|
| `p1` | passive | @1   |
| `p2` | passive | @2   |

**使用例**

```
use std::semiconductor::Crystal

module oscillator {
    instances {
        X1: Crystal(frequency: 16M)
    }
}
```

---

### NMOS_Enh (エンハンスメント N-MOSFET)

```
part NMOS_Enh {
    pins {
        g: input @1
        d: output @2
        s: passive @3
    }
    symbol: transistor_nmos_enh
    footprints {
        default: "SOT-23"
        alternatives: ["SOT-223", "DPAK"]
    }
}
```

**ピン配置**

| ピン | 方向   | 位置 | 説明     |
|------|--------|------|----------|
| `g`  | input  | @1   | ゲート   |
| `d`  | output | @2   | ドレイン |
| `s`  | passive| @3   | ソース   |

**使用例**

```
use std::semiconductor::NMOS_Enh
use std::power::{VCC, GND}

module nmos_enh_switch {
    instances {
        M1: NMOS_Enh
        PWR: VCC
        GND0: GND
    }
    connections {
        PWR.pin -- M1.d
        M1.s -- GND0.pin
    }
}
```

---

### NMOS_Dep (空乏型 N-MOSFET)

```
part NMOS_Dep {
    pins {
        g: input @1
        d: output @2
        s: passive @3
    }
    symbol: transistor_nmos_dep
    footprints {
        default: "SOT-23"
        alternatives: ["SOT-223", "DPAK"]
    }
}
```

**ピン配置**

| ピン | 方向   | 位置 | 説明     |
|------|--------|------|----------|
| `g`  | input  | @1   | ゲート   |
| `d`  | output | @2   | ドレイン |
| `s`  | passive| @3   | ソース   |

---

### PMOS_Enh (エンハンスメント P-MOSFET)

```
part PMOS_Enh {
    pins {
        g: input @1
        d: output @2
        s: passive @3
    }
    symbol: transistor_pmos_enh
    footprints {
        default: "SOT-23"
        alternatives: ["SOT-223", "DPAK"]
    }
}
```

**ピン配置**

| ピン | 方向   | 位置 | 説明     |
|------|--------|------|----------|
| `g`  | input  | @1   | ゲート   |
| `d`  | output | @2   | ドレイン |
| `s`  | passive| @3   | ソース   |

---

### PMOS_Dep (空乏型 P-MOSFET)

```
part PMOS_Dep {
    pins {
        g: input @1
        d: output @2
        s: passive @3
    }
    symbol: transistor_pmos_dep
    footprints {
        default: "SOT-23"
        alternatives: ["SOT-223", "DPAK"]
    }
}
```

**ピン配置**

| ピン | 方向   | 位置 | 説明     |
|------|--------|------|----------|
| `g`  | input  | @1   | ゲート   |
| `d`  | output | @2   | ドレイン |
| `s`  | passive| @3   | ソース   |

---

## 集積回路 (`ic.alib`)

### OpAmp (オペアンプ)

```
part OpAmp {
    pins {
        inp: input @1
        inm: input @2
        out: output @3
        vcc: power @4
        vee: power @5
    }
    symbol: op_amp
    footprints {
        default: "SOIC-8"
        alternatives: ["DIP-8", "MSOP-8"]
    }
}
```

**ピン配置**

| ピン  | 方向   | 位置 | 説明             |
|-------|--------|------|------------------|
| `inp` | input  | @1   | 非反転入力       |
| `inm` | input  | @2   | 反転入力         |
| `out` | output | @3   | 出力             |
| `vcc` | power  | @4   | 正電源           |
| `vee` | power  | @5   | 負電源           |

**フットプリント**

| パッケージ | 説明                   |
|------------|------------------------|
| SOIC-8     | デフォルト、表面実装   |
| DIP-8      | スルーホール           |
| MSOP-8     | 小型表面実装           |

**使用例**

```
use std::ic::OpAmp
use std::passive::{Resistor, Capacitor}
use std::power::{VCC, GND}

module inverting_amp {
    instances {
        U1: OpAmp
        R_IN: Resistor(value: 10k)
        R_FB: Resistor(value: 100k)
        PWR: VCC
        GND0: GND
    }
    connections {
        R_IN.p2 -- U1.inm
        R_FB.p1 -- U1.inm
        R_FB.p2 -- U1.out
        U1.inp -- GND0.pin
        U1.vcc -- PWR.pin
        U1.vee -- GND0.pin
    }
}
```

---

### LM358 — デュアルオペアンプ

```
part LM358 {
    pins {
        out_a: output @1
        inm_a: input @2
        inp_a: input @3
        gnd: ground @4
        inp_b: input @5
        inm_b: input @6
        out_b: output @7
        vcc: power @8
    }
    symbol: ic(left: 4, right: 4)
    units {
        A {
            pins: {
                inp: inp_a
                inm: inm_a
                out: out_a
            }
            symbol: op_amp_signal
        }
        B {
            pins: {
                inp: inp_b
                inm: inm_b
                out: out_b
            }
            symbol: op_amp_signal
        }
        _PWR {
            pins: {
                vcc: vcc
                vee: gnd
            }
            symbol: op_amp_power
        }
    }
    footprints {
        default: "SOIC-8"
        alternatives: ["DIP-8"]
    }
}
```

**ピンアサイン**

| ピン     | 方向    | パッド | 説明                        |
|----------|---------|--------|-----------------------------|
| `out_a`  | output  | @1     | チャンネル A 出力           |
| `inm_a`  | input   | @2     | チャンネル A 反転入力       |
| `inp_a`  | input   | @3     | チャンネル A 非反転入力     |
| `gnd`    | ground  | @4     | 共有グランド                |
| `inp_b`  | input   | @5     | チャンネル B 非反転入力     |
| `inm_b`  | input   | @6     | チャンネル B 反転入力       |
| `out_b`  | output  | @7     | チャンネル B 出力           |
| `vcc`    | power   | @8     | 共有電源（正側）            |

**ユニット** — シグナルゲート A/B は 3 ピンの `op_amp_signal` ビルトインを使用。共有電源ピンは専用の `_PWR` ユニット (2 ピン `op_amp_power` ビルトイン) に載せます。デフォルトでは `U1: LM358` はパッケージレベルの `ic(4, 4)` シンボル 1 個として描画されます。3 シンボル分割 (`U1A`, `U1B`, `U1_PWR`) にしたい場合は `U1: LM358 expand: true` と書きます。各 part ピンはちょうど 1 つのユニットに所属します (詳細は [DSL Part Definition §8](ja-DSL-Part-Definition.md#8-ユニットブロック))。

**使用例**

```
use std::ic::LM358

module dual_inverter {
    instances {
        U1: LM358
        R_IN_A: Resistor(value: 10k)
        R_FB_A: Resistor(value: 100k)
    }
    connections {
        R_IN_A.p2 -> U1.inm_a
        U1.out_a -> R_FB_A.p1
        R_FB_A.p2 -> U1.inm_a
    }
}
```

`expand: true` を付けない場合、`U1` は単一の `ic(4, 4)` パッケージシンボルとして描画されます。`expand: true` を付けると `U1` は **3 つ** のシンボル `U1A` (op-amp ゲート A) / `U1B` (op-amp ゲート B) / `U1_PWR` (共有 VCC/VEE 電源ブロック) に分割されます。分割時、`U1.vcc` / `U1.gnd` は `U1_PWR.vcc` / `U1_PWR.vee` に解決されます。

---

### Regulator3Pin (3端子レギュレータ)

```
part Regulator3Pin {
    params {
        output_voltage: Volt = 5.0
    }
    pins {
        vin: power @1
        gnd: ground @2
        vout: power @3
    }
    symbol: regulator_3pin
    footprints {
        default: "TO-220"
        alternatives: ["TO-252", "SOT-223"]
    }
}
```

**ピン配置**

| ピン   | 方向   | 位置 | 説明         |
|--------|--------|------|--------------|
| `vin`  | power  | @1   | 入力電圧     |
| `gnd`  | ground | @2   | グランド     |
| `vout` | power  | @3   | 出力電圧     |

**フットプリント**

| パッケージ | 説明                   |
|------------|------------------------|
| TO-220     | デフォルト、スルーホール |
| TO-252     | DPAK、表面実装         |
| SOT-223    | 小型表面実装           |

**使用例**

```
use std::ic::Regulator3Pin
use std::passive::{Capacitor}
use std::power::GND

module lm7805 {
    instances {
        U1: Regulator3Pin(output_voltage: 5.0)
        CIN: Capacitor(value: 100n)
        COUT: Capacitor(value: 10u)
        GND0: GND
    }
    connections {
        U1.vin -- CIN.p1
        CIN.p2 -- GND0.pin
        U1.vout -- COUT.p1
        COUT.p2 -- GND0.pin
        U1.gnd -- GND0.pin
    }
}
```

---

### OpAmpSignal — オペアンプ信号ユニット

電源ピンなしの抽象オペアンプシンボル（三角形）。ブロック図、または多ユニットパーツの信号ユニットとして使用。

```
part OpAmpSignal {
    pins {
        INP: input @1
        INM: input @2
        OUT: output @3
    }
    symbol: op_amp_signal
    footprints { default: "Virtual" }
}
```

| ピン   | 方向   | 役割                |
|--------|--------|---------------------|
| `INP`  | input  | 非反転入力 (+)      |
| `INM`  | input  | 反転入力 (−)        |
| `OUT`  | output | 出力                |

---

### OpAmpPower — オペアンプ電源ユニット

`OpAmpSignal` と組み合わせて使う電源レールブロック。

```
part OpAmpPower {
    pins {
        VCC: power @1
        VEE: power @2
    }
    symbol: op_amp_power
    footprints { default: "Virtual" }
}
```

| ピン   | 方向  | 役割         |
|--------|-------|--------------|
| `VCC`  | power | 正電源       |
| `VEE`  | power | 負電源       |

---

### Timer555 — 555 タイマー IC

NE555 / LM555 アスタブル・モノステーブルタイマー。`ic(4,4)` シンボルを使用。

```
part Timer555 {
    pins {
        gnd: ground @1    trig: input @2
        out: output @3    rst: input @4
        ctrl: input @5    thr: input @6
        dis: passive @7   vcc: power @8
    }
    symbol: ic(left: 4, right: 4)
    footprints { default: "DIP-8" }
}
```

| ピン   | 方向   | 説明              |
|--------|--------|-------------------|
| `gnd`  | ground | グラウンド        |
| `trig` | input  | トリガー          |
| `out`  | output | 出力              |
| `rst`  | input  | リセット（負論理）|
| `ctrl` | input  | 制御電圧          |
| `thr`  | input  | スレッショルド    |
| `dis`  | passive| ディスチャージ    |
| `vcc`  | power  | 電源 (4.5–16 V)   |

---

### Logic74HC00 — クワッド 2入力 NAND ゲート

74HC00。4 個の独立した NAND ゲートを搭載。`ic(7,7)` シンボルを使用。

```
part Logic74HC00 {
    pins {
        a1: input @1   b1: input @2   y1: output @3
        a2: input @4   b2: input @5   y2: output @6
        gnd: ground @7
        y3: output @8  a3: input @9   b3: input @10
        y4: output @11 a4: input @12  b4: input @13
        vcc: power @14
    }
    symbol: ic(left: 7, right: 7)
    footprints { default: "DIP-14" }
}
```

ゲート A–D: `a1`/`b1`/`y1`、`a2`/`b2`/`y2`、`a3`/`b3`/`y3`、`a4`/`b4`/`y4`。
電源: `vcc` (@14) / `gnd` (@7)。

---

### ATmega328P — 8ビット AVR マイコン

Arduino Uno の MCU。28 ピン DIP / 32 ピン TQFP。`ic(14, 14)` シンボルを使用。

```
part ATmega328P {
    pins {
        rst: input @1   rxd: input @2   txd: output @3
        d2: passive @4  d3: passive @5  d4: passive @6
        vcc: power @7   gnd: ground @8
        xtal1: passive @9  xtal2: passive @10
        d5–d13: passive @11–@19
        avcc: power @20 aref: passive @21 agnd: ground @22
        a0–a5: passive @23–@28
    }
    symbol: ic(left: 14, right: 14)
    footprints { default: "DIP-28" }
}
```

主要ピン: `vcc`/@7、`gnd`/@8、`avcc`/@20、`agnd`/@22、`rst`/@1、`xtal1`/@9、`xtal2`/@10、デジタル I/O `d2`–`d13`、アナログ `a0`–`a5`、USART `rxd`/`txd`。

---

### STM32F103C8 — ARM Cortex-M3 マイコン

48 ピン LQFP「Blue Pill」MCU。4 辺 `ic(left:12, right:12, top:12, bottom:12)` シンボルを使用。

```
part STM32F103C8 {
    // 48 ピンを 4 辺に配置。
    symbol: ic(left: 12, right: 12, top: 12, bottom: 12)
    footprints { default: "LQFP-48" }
}
```

左 (@1–12): `vbat`、`pc13`–`pc15`、`osc_in`/`osc_out`、`nrst`、`vssa`、`vdda`、`pa0`–`pa2`。
下 (@13–24): `pa3`–`pa7`、`pb0`–`pb2`、`pb10`–`pb11`、`vss_1`、`vdd_1`。
右 (@25–36): `pb12`–`pb15`、`pa8`–`pa13`、`vss_2`、`vdd_2`。
上 (@37–48): `pa14`–`pa15`、`pb3`–`pb9`、`boot0`、`vss_3`、`vdd_3`。

---

### RP2350A — デュアルコア ARM/RISC-V マイコン

60 ピン QFN Raspberry Pi RP2350A。`ic(left:15, right:15, top:15, bottom:15)` シンボルを使用。

```
part RP2350A {
    // 60 ピンを 4 辺に配置。
    symbol: ic(left: 15, right: 15, top: 15, bottom: 15)
    footprints { default: "QFN-60" }
}
```

左 (@1–15): `iovdd_1`、`gp0`–`gp12`。
下 (@16–30): `gp13`–`gp15`、`testen`、`xin`/`xout`、`iovdd_3`、`dvdd_1`、`swclk`/`swd`/`run`、`gp16`–`gp19`。
右 (@31–45): `gp20`–`gp29`、`adc_avdd`、`vreg_vin`/`vreg_lx`/`vreg_vout`。
上 (@46–60): `usb_vdd`、`usb_dm`/`usb_dp`、`iovdd_5`、`dvdd_2`、`qspi_sd3`/`qspi_sclk`/`qspi_sd0`–`sd2`、`iovdd_6`、`dvdd_3`。

---

## コネクタ (`connector.alib`)

### Connector1 (1ピンコネクタ)

```
part Connector1 {
    pins {
        pin_1: passive @1
    }
    symbol: connector(count: 1)
    footprints {
        default: "PinHeader_1x01_P2.54mm"
        alternatives: ["TestPoint_Pad_1.0x1.0mm"]
    }
}
```

**ピン配置**

| ピン    | 方向    | 位置 |
|---------|---------|------|
| `pin_1` | passive | @1   |

**使用例**

```
use std::connector::Connector1

module test_point_demo {
    instances {
        TP1: Connector1 place: (0, 0)
    }
}
```

---

### Connector2 (2ピンコネクタ)

```
part Connector2 {
    pins {
        pin_1: passive @1
        pin_2: passive @2
    }
    symbol: connector(count: 2)
    footprints {
        default: "PinHeader_1x02_P2.54mm"
    }
}
```

**ピン配置**

| ピン    | 方向    | 位置 |
|---------|---------|------|
| `pin_1` | passive | @1   |
| `pin_2` | passive | @2   |

**使用例**

```
use std::connector::Connector2
use std::power::{VCC, GND}

module power_input {
    instances {
        J1: Connector2
        PWR: VCC
        GND0: GND
    }
    connections {
        J1.pin_1 -- PWR.pin
        J1.pin_2 -- GND0.pin
    }
}
```

---

### Connector3 (3ピンコネクタ)

```
part Connector3 {
    pins {
        pin_1: passive @1
        pin_2: passive @2
        pin_3: passive @3
    }
    symbol: connector(count: 3)
    footprints {
        default: "PinHeader_1x03_P2.54mm"
    }
}
```

**ピン配置**

| ピン    | 方向    | 位置 |
|---------|---------|------|
| `pin_1` | passive | @1   |
| `pin_2` | passive | @2   |
| `pin_3` | passive | @3   |

---

### Connector4 (4ピンコネクタ)

```
part Connector4 {
    pins {
        pin_1: passive @1
        pin_2: passive @2
        pin_3: passive @3
        pin_4: passive @4
    }
    symbol: connector(count: 4)
    footprints {
        default: "PinHeader_1x04_P2.54mm"
    }
}
```

**ピン配置**

| ピン    | 方向    | 位置 |
|---------|---------|------|
| `pin_1` | passive | @1   |
| `pin_2` | passive | @2   |
| `pin_3` | passive | @3   |
| `pin_4` | passive | @4   |

**使用例**

```
use std::connector::Connector4

module sensor_header {
    instances {
        J1: Connector4
    }
    connections {
        J1.pin_1 -- vcc_net
        J1.pin_2 -- data_net
        J1.pin_3 -- clk_net
        J1.pin_4 -- gnd_net
    }
}
```

---

### Connector5 (5ピンコネクタ)

```
part Connector5 {
    pins {
        pin_1: passive @1  pin_2: passive @2  pin_3: passive @3
        pin_4: passive @4  pin_5: passive @5
    }
    symbol: connector(count: 5)
    footprints { default: "PinHeader_1x05_P2.54mm" }
}
```

| ピン    | 方向    | 位置 |
|---------|---------|------|
| `pin_1`…`pin_5` | passive | @1…@5 |

---

### Connector6 (6ピンコネクタ)

```
part Connector6 {
    pins {
        pin_1: passive @1  pin_2: passive @2  pin_3: passive @3
        pin_4: passive @4  pin_5: passive @5  pin_6: passive @6
    }
    symbol: connector(count: 6)
    footprints { default: "PinHeader_1x06_P2.54mm" }
}
```

| ピン    | 方向    | 位置 |
|---------|---------|------|
| `pin_1`…`pin_6` | passive | @1…@6 |

---

### Connector8 (8ピンコネクタ)

```
part Connector8 {
    pins {
        pin_1: passive @1  pin_2: passive @2  pin_3: passive @3
        pin_4: passive @4  pin_5: passive @5  pin_6: passive @6
        pin_7: passive @7  pin_8: passive @8
    }
    symbol: connector(count: 8)
    footprints { default: "PinHeader_1x08_P2.54mm" }
}
```

| ピン    | 方向    | 位置 |
|---------|---------|------|
| `pin_1`…`pin_8` | passive | @1…@8 |

---

### Connector10 (10ピンコネクタ)

```
part Connector10 {
    pins {
        pin_1: passive @1  pin_2: passive @2  pin_3: passive @3
        pin_4: passive @4  pin_5: passive @5  pin_6: passive @6
        pin_7: passive @7  pin_8: passive @8  pin_9: passive @9
        pin_10: passive @10
    }
    symbol: connector(count: 10)
    footprints { default: "PinHeader_1x10_P2.54mm" }
}
```

| ピン    | 方向    | 位置 |
|---------|---------|------|
| `pin_1`…`pin_10` | passive | @1…@10 |

---

### Connector12 (12ピンコネクタ)

```
part Connector12 {
    pins {
        pin_1: passive @1  pin_2: passive @2  pin_3: passive @3
        pin_4: passive @4  pin_5: passive @5  pin_6: passive @6
        pin_7: passive @7  pin_8: passive @8  pin_9: passive @9
        pin_10: passive @10  pin_11: passive @11  pin_12: passive @12
    }
    symbol: connector(count: 12)
    footprints { default: "PinHeader_1x12_P2.54mm" }
}
```

| ピン    | 方向    | 位置 |
|---------|---------|------|
| `pin_1`…`pin_12` | passive | @1…@12 |

---

### デュアルロウコネクタ

`symbol: connector(left: N, right: N)` を使う 2 列ヘッダ。ピン番号は左列上→下、次に右列上→下の順。`Alt` バリアントは `numbering: 1`（奇数ピン左・偶数ピン右の交互採番 — IDC リボン / ISP / SWD コネクタ用）。

| パーツ              | ピン | シンボル                              | フットプリント（デフォルト）    |
|---------------------|------|---------------------------------------|--------------------------------|
| `Connector2x4`      | 8    | `connector(left: 4, right: 4)`        | `PinHeader_2x04_P2.54mm`       |
| `Connector2x5`      | 10   | `connector(left: 5, right: 5)`        | `PinHeader_2x05_P2.54mm`       |
| `Connector2x10`     | 20   | `connector(left: 10, right: 10)`      | `PinHeader_2x10_P2.54mm`       |
| `Connector2x4Alt`   | 8    | `connector(left: 4, right: 4, numbering: 1)` | `PinHeader_2x04_P2.54mm` |
| `Connector2x5Alt`   | 10   | `connector(left: 5, right: 5, numbering: 1)` | `PinHeader_2x05_P2.54mm` |
| `Connector2x10Alt`  | 20   | `connector(left: 10, right: 10, numbering: 1)` | `PinHeader_2x10_P2.54mm` |

全ピンは `pin_1`…`pin_N`、方向は `passive`。

---

## 電源・グラウンドシンボル (`power.alib`)

電源・グラウンドシンボルは、ネットに電源またはグラウンド接続を示すための単一ピンパーツです。インスタンス名がそのままネット名になります（例: `VDD: PWR` で `VDD` ネットを生成）。

| パーツ           | インポートパス                  | ピン             | シンボル           | 説明                              |
|------------------|--------------------------------|------------------|--------------------|-----------------------------------|
| `PWR`            | `std::power::PWR`              | `pin: power @1`  | `power_flag`       | 電源シンボル（名前=ネット名）     |
| `PWRArrow`       | `std::power::PWRArrow`         | `pin: power @1`  | `power_arrow`      | 矢印スタイルの電源フラグ          |
| `GND`            | `std::power::GND`              | `pin: power @1`  | `gnd_flag`         | 信号グラウンド（三本線）          |
| `GNDTriangle`    | `std::power::GNDTriangle`      | `pin: power @1`  | `gnd_triangle`     | 三角形グラウンド                  |
| `GNDEarth`       | `std::power::GNDEarth`         | `pin: power @1`  | `gnd_earth`        | アースグラウンド（ハッチ線）      |
| `GNDProtective`  | `std::power::GNDProtective`    | `pin: power @1`  | `gnd_protective`   | 保護接地（円 + クロス）           |

**使用例**

```
use std::passive::Capacitor
use std::power::{PWR, PWRArrow, GND, GNDEarth}

module power_example {
    instances {
        C1: Capacitor(value: 100n)
        C2: Capacitor(value: 10u)
        VCC: PWR          // "VCC" ネットを生成
        VDD: PWRArrow     // "VDD" ネット（矢印シンボル）
        GND0: GND
        PE: GNDEarth
    }
    connections {
        VCC.pin -- C1.p1
        C1.p2 -- GND0.pin
        VDD.pin -- C2.p1
        C2.p2 -- GND0.pin
    }
}
```

---

## 接続ラベル (`signal.alib`)

接続ラベルはネットの方向（入力 / 出力 / 双方向 / トライステート / パッシブ）を示す単一ピンパーツです。回路図上でモジュール境界の入出力点を視覚的にマーキングするのに使います。`PWR` / `GND` と違ってパーツ名と `net` 宣言をセットで使い、表示される文字列はインスタンス ID ではなくネット名になります — `nets {}` ブロックの記法は [`DSL 接続 — Net Taps`](ja-DSL-Connections#net-taps--shared-power--gnd-symbols) を参照してください。

| パーツ           | インポートパス                  | ピン                      | シンボル                 | 説明                                  |
|------------------|---------------------------------|---------------------------|--------------------------|---------------------------------------|
| `SignalIn`       | `std::signal::SignalIn`         | `pin: input @1`           | `signal_label_input`     | ピン方向に先端が向く五角形 (入力)     |
| `SignalOut`      | `std::signal::SignalOut`        | `pin: output @1`          | `signal_label_output`    | ピンと逆方向に先端が向く五角形 (出力) |
| `SignalBidir`    | `std::signal::SignalBidir`      | `pin: bidirectional @1`   | `signal_label_bidir`     | 六角形の双方向矢印                    |
| `SignalTristate` | `std::signal::SignalTristate`   | `pin: output @1`          | `signal_label_tristate`  | ダイヤモンド (トライステート出力)     |
| `SignalPassive`  | `std::signal::SignalPassive`    | `pin: passive @1`         | `signal_label_passive`   | 矩形 (パッシブ / 中継ラベル)          |

**使用例**

```
use std::passive::Resistor
use std::signal::{SignalIn, SignalOut}

module LPF {
    nets {
        Vin:  input  { symbol: signal_label_input }
        Vout: output { symbol: signal_label_output }
    }
    instances {
        R1:   Resistor place: (5, 0)
        VIN:  net Vin  place: R1.p1(-3, 0)
        VOUT: net Vout place: R1.p2(3, 0)
    }
    connections {
        VIN.pin -> R1.p1
        R1.p2   -> VOUT.pin
    }
}
```

注: `input` / `output` / `bidirectional` / `passive` の電気型を持つネットは、対応する `signal_label_*` シンボルを自動的にデフォルトとして選ぶため、上の例の明示的な `{ symbol: ... }` 指定は省略可能です。

---

## クイックリファレンス表

| パーツ       | インポートパス                 | パラメータ            | ピン数 | シンボル          |
|--------------|-------------------------------|-----------------------|--------|-------------------|
| Resistor     | `std::passive::Resistor`       | `value: Ohm = 10k`    | 2      | `resistor`            |
| Capacitor    | `std::passive::Capacitor`      | `value: Farad = 100n` | 2      | `capacitor`           |
| Inductor     | `std::passive::Inductor`       | `value: Henry = 10u`  | 2      | `inductor`            |
| Schottky     | `std::semiconductor::Schottky` | —                     | 2      | `schottky`            |
| TVS          | `std::semiconductor::TVS`      | `voltage: Volt = 5.0` | 2      | `tvs`                 |
| Crystal      | `std::semiconductor::Crystal`  | `frequency: Hertz = 16M` | 2   | `crystal`             |
| NMOS_Enh     | `std::semiconductor::NMOS_Enh` | —                     | 3      | `transistor_nmos_enh` |
| NMOS_Dep     | `std::semiconductor::NMOS_Dep` | —                     | 3      | `transistor_nmos_dep` |
| PMOS_Enh     | `std::semiconductor::PMOS_Enh` | —                     | 3      | `transistor_pmos_enh` |
| PMOS_Dep     | `std::semiconductor::PMOS_Dep` | —                     | 3      | `transistor_pmos_dep` |
| Regulator3Pin| `std::ic::Regulator3Pin`       | `output_voltage: Volt = 5.0` | 3 | `regulator_3pin`    |
| ResistorV    | `std::passive::ResistorV`      | `value: Ohm = 10k`    | 2      | `resistor_vertical`   |
| CapacitorP   | `std::passive::CapacitorP`     | `value: Farad = 47u`  | 2      | `capacitor_polarized` |
| Fuse         | `std::passive::Fuse`           | `rating: Ampere = 1`  | 2      | `fuse`                |
| FerriteBead  | `std::passive::FerriteBead`    | `impedance: Ohm = 60` | 2      | `ferrite_bead`        |
| Potentiometer| `std::passive::Potentiometer`  | `value: Ohm = 10k`    | 3      | `potentiometer`       |
| Transformer  | `std::passive::Transformer`    | `ratio: Float = 1.0`  | 4      | `transformer`         |
| Battery      | `std::passive::Battery`        | `voltage: Volt = 1.5` | 2      | `battery`             |
| Diode        | `std::semiconductor::Diode`    | --                    | 2      | `diode`           |
| LED          | `std::semiconductor::LED`      | --                    | 2      | `led`             |
| Zener        | `std::semiconductor::Zener`    | `voltage: Volt = 3.3` | 2     | `zener`           |
| NPN          | `std::semiconductor::NPN`      | --                    | 3      | `transistor_npn`  |
| PNP          | `std::semiconductor::PNP`      | --                    | 3      | `transistor_pnp`  |
| NMOS         | `std::semiconductor::NMOS`     | --                    | 3      | `transistor_nmos` |
| PMOS         | `std::semiconductor::PMOS`     | --                    | 3      | `transistor_pmos` |
| OpAmp        | `std::ic::OpAmp`               | --                    | 5      | `op_amp`          |
| LM358        | `std::ic::LM358`               | units A/B             | 8      | `op_amp` (×2)     |
| VoltageSourceDC | `std::passive::VoltageSourceDC` | `voltage: Volt = 5.0` | 2 | `voltage_source_dc` |
| VoltageSourceAC | `std::passive::VoltageSourceAC` | `voltage`, `frequency` | 2 | `voltage_source_ac` |
| CurrentSourceDC | `std::passive::CurrentSourceDC` | `current: Ampere = 1` | 2 | `current_source_dc` |
| CurrentSourceAC | `std::passive::CurrentSourceAC` | `current`, `frequency` | 2 | `current_source_ac` |
| OpAmpSignal  | `std::ic::OpAmpSignal`         | --                    | 3      | `op_amp_signal`   |
| OpAmpPower   | `std::ic::OpAmpPower`          | --                    | 2      | `op_amp_power`    |
| Timer555     | `std::ic::Timer555`            | --                    | 8      | `ic(4,4)`         |
| Logic74HC00  | `std::ic::Logic74HC00`         | --                    | 14     | `ic(7,7)`         |
| ATmega328P   | `std::ic::ATmega328P`          | --                    | 28     | `ic(14,14)`       |
| STM32F103C8  | `std::ic::STM32F103C8`         | --                    | 48     | `ic(12,12,12,12)` |
| RP2350A      | `std::ic::RP2350A`             | --                    | 60     | `ic(15,15,15,15)` |
| Connector1   | `std::connector::Connector1`   | --                    | 1      | `connector(1)`    |
| Connector2   | `std::connector::Connector2`   | --                    | 2      | `connector(2)`    |
| Connector3   | `std::connector::Connector3`   | --                    | 3      | `connector(3)`    |
| Connector4   | `std::connector::Connector4`   | --                    | 4      | `connector(4)`    |
| Connector5   | `std::connector::Connector5`   | --                    | 5      | `connector(5)`    |
| Connector6   | `std::connector::Connector6`   | --                    | 6      | `connector(6)`    |
| Connector8   | `std::connector::Connector8`   | --                    | 8      | `connector(8)`    |
| Connector10  | `std::connector::Connector10`  | --                    | 10     | `connector(10)`   |
| Connector12  | `std::connector::Connector12`  | --                    | 12     | `connector(12)`   |
| Connector2x4    | `std::connector::Connector2x4`    | --                 | 8      | `connector(l:4,r:4)` |
| Connector2x5    | `std::connector::Connector2x5`    | --                 | 10     | `connector(l:5,r:5)` |
| Connector2x10   | `std::connector::Connector2x10`   | --                 | 20     | `connector(l:10,r:10)` |
| Connector2x4Alt | `std::connector::Connector2x4Alt` | --                 | 8      | `connector(l:4,r:4,n:1)` |
| Connector2x5Alt | `std::connector::Connector2x5Alt` | --                 | 10     | `connector(l:5,r:5,n:1)` |
| Connector2x10Alt| `std::connector::Connector2x10Alt`| --                 | 20     | `connector(l:10,r:10,n:1)` |
| PWR          | `std::power::PWR`              | --                    | 1      | `power_flag`      |
| PWRArrow     | `std::power::PWRArrow`         | --                    | 1      | `power_arrow`     |
| GND          | `std::power::GND`              | --                    | 1      | `gnd_flag`        |
| GNDTriangle  | `std::power::GNDTriangle`      | --                    | 1      | `gnd_triangle`    |
| GNDEarth     | `std::power::GNDEarth`         | --                    | 1      | `gnd_earth`       |
| GNDProtective| `std::power::GNDProtective`    | --                    | 1      | `gnd_protective`  |

## Phase 4.5 stdlib 追加分

Aelm 0.2.0 で追加された 32 シンボルテンプレートを包む part 群。ソース: `stdlib/parts/{measurement,sources,switches,optical,thermal,transducer,antenna}.alib`。各シンボル形状は [Stdlib Symbols §13](ja-Stdlib-Symbols#13-phase-45-stdlib-追加分) を参照。


### 計測機器 (#158) — `stdlib/parts/measurement.alib`

#### `Voltmeter`

理想電圧計 — 素子両端に並列接続。

```
part Voltmeter {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: voltmeter
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `p1` | passive | プローブ |
| `p2` | passive | プローブ |

#### `Ammeter`

理想電流計 — 電流経路に直列接続。

```
part Ammeter {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: ammeter
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `p1` | passive | 直列入力 |
| `p2` | passive | 直列出力 |

#### `Ohmmeter`

理想抵抗計。

```
part Ohmmeter {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: ohmmeter
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `p1` | passive | プローブ |
| `p2` | passive | プローブ |

#### `ScopeProbe`

オシロスコーププローブ (先端 + GND クリップ)。

```
part ScopeProbe {
    pins {
        tip: passive @1
        gnd: passive @2
    }
    symbol: oscilloscope_probe
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `tip` | passive | 信号入力 |
| `gnd` | passive | GND クリップ |

#### `TestPoint`

1 端子の計測アクセス点。

```
part TestPoint {
    pins {
        pin: passive @1
    }
    symbol: test_point
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `pin` | passive | 計測アクセス |

#### `DMM`

LCD ディスプレイ付きの卓上型デジタルマルチメータ。教科書的な
円＋`V` の `Voltmeter` ではなく「実機ベンチトップ計測器」を表現
したいチュートリアル / tip 回路向け。プローブジャック `hi` / `lo`
の横にそれぞれ `+` / `−` のラベルが描画されるので極性が一目で
わかる。

```
part DMM {
    pins {
        hi: passive @1
        lo: passive @2
    }
    symbol: dmm
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `hi` | passive | 信号プローブ（`+` ジャック） |
| `lo` | passive | コモン（`−` ジャック）     |


### 独立 / 従属電源 (#157) — `stdlib/parts/sources.alib`

#### `VDC`

理想独立 DC 電圧源。

```
part VDC {
    pins {
        p_pos: passive @1
        p_neg: passive @2
    }
    symbol: voltage_source_dc
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `p_pos` | passive | 正端子 (+) |
| `p_neg` | passive | 負端子 (−) |

#### `VAC`

理想独立 AC 電圧源。

```
part VAC {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: voltage_source_ac
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `p1` | passive | 端子 1 |
| `p2` | passive | 端子 2 |

#### `IDC`

理想独立 DC 電流源。

```
part IDC {
    pins {
        p_in: passive @1
        p_out: passive @2
    }
    symbol: current_source_dc
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `p_in` | passive | 電流入力 |
| `p_out` | passive | 電流出力 |

#### `IAC`

理想独立 AC 電流源。

```
part IAC {
    pins {
        p_in: passive @1
        p_out: passive @2
    }
    symbol: current_source_ac
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `p_in` | passive | 電流入力 |
| `p_out` | passive | 電流出力 |

#### `VCVS`

電圧制御電圧源 (SPICE `E` 素子)。

```
part VCVS {
    pins {
        ctrl_p: passive @1
        ctrl_n: passive @2
        out_p: passive @3
        out_n: passive @4
    }
    symbol: vcvs
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `ctrl_p` | passive | 制御 + |
| `ctrl_n` | passive | 制御 − |
| `out_p` | passive | 出力 + |
| `out_n` | passive | 出力 − |

#### `VCCS`

電圧制御電流源 (SPICE `G` 素子)。

```
part VCCS {
    pins {
        ctrl_p: passive @1
        ctrl_n: passive @2
        out_p: passive @3
        out_n: passive @4
    }
    symbol: vccs
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `ctrl_p` | passive | 制御 + |
| `ctrl_n` | passive | 制御 − |
| `out_p` | passive | 出力 + |
| `out_n` | passive | 出力 − |

#### `CCVS`

電流制御電圧源 (SPICE `H` 素子)。

```
part CCVS {
    pins {
        ctrl_p: passive @1
        ctrl_n: passive @2
        out_p: passive @3
        out_n: passive @4
    }
    symbol: ccvs
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `ctrl_p` | passive | 制御 + |
| `ctrl_n` | passive | 制御 − |
| `out_p` | passive | 出力 + |
| `out_n` | passive | 出力 − |

#### `CCCS`

電流制御電流源 (SPICE `F` 素子)。

```
part CCCS {
    pins {
        ctrl_p: passive @1
        ctrl_n: passive @2
        out_p: passive @3
        out_n: passive @4
    }
    symbol: cccs
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `ctrl_p` | passive | 制御 + |
| `ctrl_n` | passive | 制御 − |
| `out_p` | passive | 出力 + |
| `out_n` | passive | 出力 − |


### スイッチ / リレー (#159) — `stdlib/parts/switches.alib`

#### `SwitchSPST`

単極単投スイッチ。

```
part SwitchSPST {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: switch_spst
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `p1` | passive | ポール |
| `p2` | passive | スロー |

#### `SwitchSPDT`

単極双投スイッチ。

```
part SwitchSPDT {
    pins {
        common: passive @1
        no: passive @2
        nc: passive @3
    }
    symbol: switch_spdt
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `common` | passive | 共通ポール |
| `no` | passive | 常開 |
| `nc` | passive | 常閉 |

#### `SwitchDPDT`

双極双投スイッチ (連動 2 デッキ)。

```
part SwitchDPDT {
    pins {
        a_common: passive @1
        a_no: passive @2
        a_nc: passive @3
        b_common: passive @4
        b_no: passive @5
        b_nc: passive @6
    }
    symbol: switch_dpdt
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `a_common` | passive | デッキ A 共通 |
| `a_no` | passive | デッキ A NO |
| `a_nc` | passive | デッキ A NC |
| `b_common` | passive | デッキ B 共通 |
| `b_no` | passive | デッキ B NO |
| `b_nc` | passive | デッキ B NC |

#### `RelayCoil`

リレーコイル (ソレノイド巻線)。

```
part RelayCoil {
    pins {
        a: passive @1
        b: passive @2
    }
    symbol: relay_coil
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `a` | passive | コイル端子 |
| `b` | passive | コイル端子 |

#### `RelayContact`

リレー接点デッキ (コイル連動マーカー付き SPDT 形)。

```
part RelayContact {
    pins {
        common: passive @1
        no: passive @2
        nc: passive @3
    }
    symbol: relay_contact
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `common` | passive | 共通ポール |
| `no` | passive | 常開 |
| `nc` | passive | 常閉 |


### 光学 (#159) — `stdlib/parts/optical.alib`

#### `Photodiode`

光感応型ダイオード。

```
part Photodiode {
    pins {
        a: passive @1
        k: passive @2
    }
    symbol: photodiode
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `a` | passive | アノード |
| `k` | passive | カソード |

#### `Phototransistor`

フォトトランジスタ — 外部ベース端子なしの 2 端子 NPN。

```
part Phototransistor {
    pins {
        c: output @1
        e: passive @2
    }
    symbol: phototransistor
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `c` | output | コレクタ |
| `e` | passive | エミッタ |

#### `Optocoupler`

LED + フォトトランジスタを絶縁パッケージにまとめた 4 端子オプトカプラ。

```
part Optocoupler {
    pins {
        a: passive @1
        k: passive @2
        c: passive @3
        e: passive @4
    }
    symbol: optocoupler
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `a` | passive | LED アノード |
| `k` | passive | LED カソード |
| `c` | passive | BJT コレクタ |
| `e` | passive | BJT エミッタ |


### 熱 (#159) — `stdlib/parts/thermal.alib`

#### `ThermistorNTC`

NTC サーミスタ (負の温度係数)。

```
part ThermistorNTC {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: thermistor_ntc
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `p1` | passive | 端子 |
| `p2` | passive | 端子 |

#### `ThermistorPTC`

PTC サーミスタ (正の温度係数)。

```
part ThermistorPTC {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: thermistor_ptc
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `p1` | passive | 端子 |
| `p2` | passive | 端子 |

#### `Thermocouple`

熱電対 (異種金属の接合点)。

```
part Thermocouple {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: thermocouple
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `p1` | passive | ワイヤ A |
| `p2` | passive | ワイヤ B |


### 電気機械・音響トランスデューサ (#159) — `stdlib/parts/transducer.alib`

#### `MotorDC`

DC モータ。

```
part MotorDC {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: motor_dc
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `p1` | passive | 端子 |
| `p2` | passive | 端子 |

#### `MotorAC`

AC モータ。

```
part MotorAC {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: motor_ac
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `p1` | passive | 端子 |
| `p2` | passive | 端子 |

#### `Speaker`

スピーカ / ドライバ。

```
part Speaker {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: speaker
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `p1` | passive | ボイスコイル端子 |
| `p2` | passive | ボイスコイル端子 |

#### `Buzzer`

ピエゾ / 電磁ブザー。

```
part Buzzer {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: buzzer
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `p1` | passive | 駆動端子 |
| `p2` | passive | 駆動端子 |

#### `Microphone`

マイクロホン (カプセル素子)。

```
part Microphone {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: microphone
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `p1` | passive | 素子端子 |
| `p2` | passive | 素子端子 |


### アンテナ (#159) — `stdlib/parts/antenna.alib`

#### `AntennaMonopole`

単一フィードのモノポール。

```
part AntennaMonopole {
    pins {
        feed: passive @1
    }
    symbol: antenna_monopole
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `feed` | passive | 単一フィード |

#### `AntennaDipole`

平衡 2 端子フィードのダイポール。

```
part AntennaDipole {
    pins {
        feed_p: passive @1
        feed_n: passive @2
    }
    symbol: antenna_dipole
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `feed_p` | passive | フィード + |
| `feed_n` | passive | フィード − |

#### `AntennaLoop`

閉ループ + 2 端子フィードのループアンテナ。

```
part AntennaLoop {
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: antenna_loop
}
```

| ピン | 方向 | 役割 |
|-----|------|------|
| `p1` | passive | フィード端子 |
| `p2` | passive | フィード端子 |

