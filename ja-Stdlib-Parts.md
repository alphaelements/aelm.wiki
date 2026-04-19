# 標準ライブラリ パーツカタログ

> [English version](en-Stdlib-Parts)

## 概要

Aelm 標準ライブラリ (`stdlib/`) は、5つのカテゴリファイルに分類された20個の再利用可能な電子部品定義を提供します。受動部品、半導体、IC、コネクタ、電源・グラウンドシンボルを網羅しており、一般的な回路記述に必要な部品が揃っています。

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

## コネクタ (`connector.alib`)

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

## 電源・グラウンドシンボル (`power.alib`)

電源・グラウンドシンボルは、ネットに電源またはグラウンド接続を示すための単一ピンパーツです。

| パーツ   | インポートパス        | ピン             | シンボル           | 説明                              |
|----------|----------------------|------------------|--------------------|-----------------------------------|
| `VCC`    | `std::power::VCC`    | `pin: power @1`  | `power_flag`       | 電源シンボル (T字バー)            |
| `VDD`    | `std::power::VDD`    | `pin: power @1`  | `power_flag`       | 電源シンボル (T字バー)            |
| `POWER`  | `std::power::POWER`  | `pin: power @1`  | `power_arrow`      | 電源矢印                          |
| `GND`    | `std::power::GND`    | `pin: passive @1`| `gnd_flag`         | 信号グラウンド (三本線)           |
| `CGND`   | `std::power::CGND`   | `pin: passive @1`| `gnd_triangle`     | シャーシグラウンド (三角形)       |
| `EGND`   | `std::power::EGND`   | `pin: passive @1`| `gnd_earth`        | アースグラウンド (ハッチ線)       |
| `PGND`   | `std::power::PGND`   | `pin: passive @1`| `gnd_protective`   | 保護接地 (円 + アース)            |

**使用例**

```
use std::passive::Capacitor
use std::power::{VCC, VDD, GND, CGND}

module power_example {
    instances {
        C1: Capacitor(value: 100n)
        C2: Capacitor(value: 10u)
        PWR_A: VCC
        PWR_D: VDD
        GND0: GND
        GND1: CGND
    }
    connections {
        PWR_A.pin -- C1.p1
        C1.p2 -- GND0.pin
        PWR_D.pin -- C2.p1
        C2.p2 -- GND1.pin
    }
}
```

---

## クイックリファレンス表

| パーツ       | インポートパス                 | パラメータ            | ピン数 | シンボル          |
|--------------|-------------------------------|-----------------------|--------|-------------------|
| Resistor     | `std::passive::Resistor`       | `value: Ohm = 10k`   | 2      | `resistor`        |
| Capacitor    | `std::passive::Capacitor`      | `value: Farad = 100n` | 2     | `capacitor`       |
| Inductor     | `std::passive::Inductor`       | `value: Henry = 10u`  | 2     | `inductor`        |
| Diode        | `std::semiconductor::Diode`    | --                    | 2      | `diode`           |
| LED          | `std::semiconductor::LED`      | --                    | 2      | `led`             |
| Zener        | `std::semiconductor::Zener`    | `voltage: Volt = 3.3` | 2     | `zener`           |
| NPN          | `std::semiconductor::NPN`      | --                    | 3      | `transistor_npn`  |
| PNP          | `std::semiconductor::PNP`      | --                    | 3      | `transistor_pnp`  |
| NMOS         | `std::semiconductor::NMOS`     | --                    | 3      | `transistor_nmos` |
| PMOS         | `std::semiconductor::PMOS`     | --                    | 3      | `transistor_pmos` |
| OpAmp        | `std::ic::OpAmp`               | --                    | 5      | `op_amp`          |
| LM358        | `std::ic::LM358`               | units A/B             | 8      | `op_amp` (×2)     |
| Connector2   | `std::connector::Connector2`   | --                    | 2      | `connector(2)`    |
| Connector4   | `std::connector::Connector4`   | --                    | 4      | `connector(4)`    |
| VCC          | `std::power::VCC`              | --                    | 1      | `power_flag`      |
| VDD          | `std::power::VDD`              | --                    | 1      | `power_flag`      |
| POWER        | `std::power::POWER`            | --                    | 1      | `power_arrow`     |
| GND          | `std::power::GND`              | --                    | 1      | `gnd_flag`        |
| CGND         | `std::power::CGND`             | --                    | 1      | `gnd_triangle`    |
| EGND         | `std::power::EGND`             | --                    | 1      | `gnd_earth`       |
| PGND         | `std::power::PGND`             | --                    | 1      | `gnd_protective`  |
