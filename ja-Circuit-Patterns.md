> 📖 [English version](en-Circuit-Patterns)

# 回路パターン集

## 1. 概要

このガイドでは、よく使われる電子回路パターンを完全な AELM DSL コードとして紹介します。各パターンにはパート定義、モジュール配線、設計に必要な主要方程式が含まれており、コピーしてすぐに使えます。

すべての例は自己完結しています -- 任意のブロックを `.aelm` ファイルに貼り付け、AELM エディタで開くとレンダリングされた回路図を確認できます。

---

## 2. 分圧回路（Voltage Divider）

分圧回路は、入力電圧の一部を出力として取り出します。直列に接続した2つの抵抗が電源電圧を比例配分します。

**主要方程式:** `Vout = VCC * R2 / (R1 + R2)`

R1 = R2 = 10k（等しい抵抗値）の場合、出力は電源電圧のちょうど半分になります。

```aelm
part Resistor {
    params { value: Ohm = 10k }
    pins { p1: passive @1  p2: passive @2 }
    symbol: resistor
}

part VCC {
    pins { pin: power @1 }
    symbol: power_flag
}

part GND {
    pins { pin: passive @1 }
    symbol: gnd_flag
}

module VoltageDivider {
    instances {
        R1: Resistor(value: 10k) place: (5, 3)
        R2: Resistor(value: 10k) place: (5, 7) rot: 90
        PWR: VCC place: (5, 1)
        GND1: GND place: (5, 11)
    }
    connections {
        PWR.pin -> R1.p1
        R1.p2 -> R2.p1
        R2.p2 -> GND1.pin
    }
}
```

![ja-Circuit-Patterns example 0](images/ja-Circuit-Patterns_0.svg)

出力電圧は R1.p2 と R2.p1 の接続点から取り出します。R1 と R2 の比率を変えることで出力電圧を調整できます。たとえば R1 = 30k、R2 = 10k とすると Vout = VCC / 4 になります。

---

## 3. LED ドライバ（電流制限抵抗付き）

最もシンプルな実用回路です。抵抗が LED に流れる電流を制限し、LED の焼損を防ぎます。

**主要方程式:** `R = (VCC - Vf) / If`

一般的な赤色 LED（Vf = 2.0V、If = 20mA）を 5V 電源で使用する場合: R = (5 - 2) / 0.02 = 150 ohm。

```aelm
part Resistor {
    params { value: Ohm = 150 }
    pins { a: passive @1  b: passive @2 }
    symbol: resistor
}

part LED {
    pins { anode: passive @1  cathode: passive @2 }
    symbol: led
}

part VCC {
    pins { pin: power @1 }
    symbol: power_flag
}

part GND {
    pins { pin: passive @1 }
    symbol: gnd_flag
}

module LedDriver {
    instances {
        R1: Resistor(value: 150) place: (5, 3) rot: 90
        D1: LED place: (5, 7) rot: 90
        PWR: VCC place: (5, 1)
        GND1: GND place: (5, 11)
    }
    connections {
        PWR.pin -> R1.a
        R1.b -> D1.anode
        D1.cathode -> GND1.pin
    }
}
```

![ja-Circuit-Patterns example 1](images/ja-Circuit-Patterns_1.svg)

電流は VCC から R1（電流制限）を通り、LED（アノードからカソード）を通ってグランドに流れます。抵抗は LED の前（ハイサイド）に配置するのが慣例です。順序は電流値に影響しません。

---

## 4. エミッタ接地増幅回路（Common-Emitter Amplifier）

エミッタ接地構成は、最も広く使われるトランジスタ増幅回路のトポロジです。ベースバイアス抵抗が動作点を設定し、コレクタ負荷抵抗が電流変化を電圧に変換し、エミッタ抵抗が熱安定性を提供します。

**主要方程式:**
- `Ic ~ (VCC - Vbe) / R_BIAS * hFE`（概算、バイアス方式に依存）
- `Av ~ -R_LOAD / R_E`（エミッタ帰還付き電圧利得）

```aelm
part Resistor {
    params { value: Ohm = 10k }
    pins { a: passive @1  b: passive @2 }
    symbol: resistor
}

part NPN {
    pins {
        b: input @1
        c: output @2
        e: passive @3
    }
    symbol: transistor_npn
}

part VCC {
    pins { pin: passive @1 }
    symbol: power_flag
}

part GND {
    pins { pin: passive @1 }
    symbol: gnd_flag
}

module CommonEmitter {
    instances {
        Q1: NPN place: (8, 8)
        R_BIAS: Resistor(value: 100k) place: Q1.b(-3, 0)
        R_LOAD: Resistor(value: 4.7k) place: Q1.c(0, -3) rot: 90
        R_E: Resistor(value: 1k) place: Q1.e(0, 3) rot: 90
        PWR: VCC place: (8, 2)
        GND1: GND place: (8, 14)
    }
    connections {
        // バイアスネットワーク
        PWR.pin -> R_BIAS.a
        R_BIAS.b -> Q1.b
        // コレクタ負荷
        PWR.pin -> R_LOAD.a
        R_LOAD.b -> Q1.c
        // エミッタ帰還
        Q1.e -> R_E.a
        R_E.b -> GND1.pin
    }
}
```

![ja-Circuit-Patterns example 2](images/ja-Circuit-Patterns_2.svg)

入力信号は R_BIAS.a に印加します（実用上は AC 結合）。増幅・反転された出力は Q1.c ノードに現れます。R_E は負帰還を提供し、利得の低下と引き換えに動作の安定性を高めます。

---

## 5. 定電流源（カレントミラー）

カレントミラーは、2つのマッチしたトランジスタを使って基準電流をコピーします。片側の抵抗で基準電流を設定し、ミラー側のトランジスタが負荷の変化に関係なくその電流を再現します。

**主要方程式:** `Ic = Vbe(Q1) / R_E ~ 0.6V / R_E`

```aelm
part NPN {
    pins {
        b: input @1
        c: output @2
        e: passive @3
    }
    symbol: transistor_npn
}

part Resistor {
    pins { a: passive @1  b: passive @2 }
    symbol: resistor
}

part VCC {
    pins { pin: passive @1 }
    symbol: power_flag
}

part GND {
    pins { pin: passive @1 }
    symbol: gnd_flag
}

module CurrentMirror {
    instances {
        Q1: NPN place: (5, 8)
        Q2: NPN place: (14, 8)
        RC1: Resistor place: Q1.c(0, -4) rot: 90
        RC2: Resistor place: Q2.c(0, -4) rot: 90
        RE: Resistor place: Q2.e(0, 4) rot: 180
        VCC1: VCC place: (6, 1)
        VCC2: VCC place: (15, 1)
        GND1: GND place: (6, 11)
        GND2: GND place: (15, 15)
    }
    connections {
        // VCC からコレクタ抵抗へ
        VCC1.pin -> RC1.a
        RC1.b -> Q1.c
        VCC2.pin -> RC2.a
        RC2.b -> Q2.c
        // ミラー接続: Q1 コレクタが Q2 ベースを駆動
        Q1.c -> Q2.b
        // ベースバイアス
        Q1.b -> RE.a
        RE.b -> Q2.e
        // エミッタからグランドへ
        Q1.e -> GND1.pin
        Q2.e -> RE.a
        RE.b -> GND2.pin
    }
}
```

![ja-Circuit-Patterns example 3](images/ja-Circuit-Patterns_3.svg)

Q1 はダイオード接続（コレクタが Q2 のベースに接続）されています。Q1 に流れる電流が基準となり、Q2 はその電流をコレクタ側にミラーします。エミッタ抵抗 RE はマッチング精度を向上させます。

---

## 6. RC ローパスフィルタ

最もシンプルなアナログフィルタです。直列の抵抗とコンデンサにより、高周波成分を減衰させ低周波成分を通過させます。

**主要方程式:** `fc = 1 / (2 * pi * R * C)`

R = 4.7k、C = 100nF の場合: fc = 1 / (2 * 3.14159 * 4700 * 0.0000001) ~ 339 Hz。

```aelm
part Resistor {
    params { value: Ohm = 4.7k }
    pins { a: passive @1  b: passive @2 }
    symbol: resistor
}

part Capacitor {
    params { value: Farad = 100n }
    pins { a: passive @1  b: passive @2 }
    symbol: capacitor
}

part GND {
    pins { pin: passive @1 }
    symbol: gnd_flag
}

module RcLowPass {
    ports {
        inp: input in left.1
        outp: output out right.1
        gnd: passive in bottom.1
    }
    instances {
        R1: Resistor(value: 4.7k) place: (3, 5)
        C1: Capacitor(value: 100n) place: (8, 8) rot: 90
        GND1: GND place: (8, 12)
    }
    connections {
        inp -> R1.a
        R1.b -> C1.a
        R1.b -> outp
        C1.b -> GND1.pin
    }
}
```

![ja-Circuit-Patterns example 4](images/ja-Circuit-Patterns_4.svg)

入力信号は R1 を通って入ります。R1.b と C1.a の接合点で、カットオフ周波数以下の周波数は出力へ通過し、それより高い周波数はコンデンサを通じてグランドへ分流されます。このモジュールはポートを使用しているため、大規模設計のサブ回路として再利用できます。

---

## 7. オペアンプ反転増幅回路

入力抵抗とフィードバック抵抗を備えたオペアンプは、精密な反転増幅器を構成します。利得は抵抗比のみで決定され、オペアンプ自体の利得には依存しません。

**主要方程式:** `Gain = -Rf / Rin`

Rin = 10k、Rf = 100k の場合、電圧利得は -10（反転、10倍増幅）です。

```aelm
part Resistor {
    params { value: Ohm = 10k }
    pins { a: passive @1  b: passive @2 }
    symbol: resistor
}

part OpAmp {
    pins {
        INP: input @1
        INM: input @2
        OUT: output @3
        VCC: power @4
        VEE: power @5
    }
    symbol: op_amp
}

part VCC {
    pins { pin: power @1 }
    symbol: power_flag
}

part GND {
    pins { pin: passive @1 }
    symbol: gnd_flag
}

module InvertingAmplifier {
    ports {
        vin: input in left.1
        vout: output out right.1
        vcc: power in top.1
        gnd: passive in bottom.1
    }
    instances {
        Rin: Resistor(value: 10k) place: (3, 8)
        Rf: Resistor(value: 100k) place: (8, 5)
        U1: OpAmp place: (8, 8)
        PWR: VCC place: (8, 2)
        GND1: GND place: (8, 14)
    }
    connections {
        // Rin を通じて反転入力へ
        vin -> Rin.a
        Rin.b -> U1.INM
        // 出力から反転入力へのフィードバック
        U1.OUT -> Rf.b
        Rf.a -> U1.INM
        // 非反転入力をグランドへ（仮想接地）
        GND1.pin -> U1.INP
        // 電源
        PWR.pin -> U1.VCC
        GND1.pin -> U1.VEE
        // 出力
        U1.OUT -> vout
    }
}
```

![ja-Circuit-Patterns example 5](images/ja-Circuit-Patterns_5.svg)

反転入力（INM）は仮想接地点です -- フィードバックループにより、非反転入力（INP）と同じ電圧（グランド）に保たれます。入力電流 Vin/Rin はフィードバック電流 Vout/Rf と等しくなり、利得の公式が導かれます。

---

## 8. 階層設計 -- 再利用可能なサブモジュール

AELM は階層設計をサポートしています。ポートを持つモジュールを定義し、親モジュール内で他のコンポーネントと同様にインスタンス化できます。これにより、テスト済みの再利用可能なブロックから複雑なシステムを構築できます。

```aelm
part Resistor {
    params { value: Ohm = 10k }
    pins { a: passive @1  b: passive @2 }
    symbol: resistor
}

part NPN {
    pins {
        b: input @1
        c: output @2
        e: passive @3
    }
    symbol: transistor_npn
}

part VCC {
    pins { pin: passive @1 }
    symbol: power_flag
}

part GND {
    pins { pin: passive @1 }
    symbol: gnd_flag
}

// ポートを定義した再利用可能な増幅段
module Amplifier {
    ports {
        inp: passive in left.1
        out: passive out right.1
        vcc: power in top.1
        gnd: power in bottom.1
    }
    instances {
        Q1: NPN place: (5, 5)
        R_BIAS: Resistor place: Q1.b(-2, 0)
        R_LOAD: Resistor place: Q1.c(0, -2) rot: 90
    }
    connections {
        inp -> R_BIAS.a
        R_BIAS.b -> Q1.b
        vcc -> R_LOAD.a
        R_LOAD.b -> Q1.c
        Q1.c -> out
        Q1.e -> gnd
    }
}

// 2つの Amplifier インスタンスを使用するトップレベル設計
module MainBoard {
    instances {
        AMP1: Amplifier place: (5, 8)
        AMP2: Amplifier place: (15, 8)
        R_COUPLING: Resistor place: (10, 8)
        PWR: VCC place: (5, 2)
        GND1: GND place: (15, 14)
    }
    connections {
        // 電源分配
        PWR.pin -> AMP1.vcc
        PWR.pin -> AMP2.vcc
        // 信号経路: AMP1 -> 結合抵抗 -> AMP2
        AMP1.out -> R_COUPLING.a
        R_COUPLING.b -> AMP2.inp
        // グランド
        AMP1.gnd -> GND1.pin
        AMP2.gnd -> GND1.pin
    }
}
```

![ja-Circuit-Patterns example 6](images/ja-Circuit-Patterns_6.svg)

`Amplifier` モジュールは4つのポート（`inp`、`out`、`vcc`、`gnd`）を宣言しており、インスタンス化されるとこれらがピンとして機能します。`MainBoard` モジュールは2つのアンプインスタンスを作成し、結合抵抗を介してカスケード接続しています。各 `Amplifier` は独立したユニットであり、個別にテスト、修正、交換が可能です。

**階層回路の設計のコツ:**

- `ports` には方向（`in`、`out`、`inout`）と配置面（`left.1`、`right.1`、`top.1`、`bottom.1`）を定義する
- ポート名は内部実装ではなく、信号の意味を表す名前にする
- サブモジュールは再利用性を最大化するため、単一機能に集中させる

---

## 9. ブロック図 -- システムレベル俯瞰

ブロック図はシステム全体をサブシステム粒度でスケッチします。各ノードは `block(shape: ..., label: ...)` のインスタンスで、接続はバンドルポートまたは `flow { }` エッジ経由です。`stereotype: block_diagram` ヒントでレンダラがブロックレーン既定値に切り替わります。

まだ回路を分解中の初期段階で使う定番パターンです。実行可能サンプルは `examples/block_symbol_gallery.aelm`。

```aelm
bundle I2C {
    signals {
        sda: bidirectional
        scl: output
    }
    style { bundle_marker: slash }
}

module SensorHub {
    stereotype: block_diagram

    instances {
        MCU:    block(shape: rect,     label: "MCU") {
            ports {
                i2c_out: I2C out
            }
        }
        TEMP:   block(shape: sensor,   label: "Temp Sensor") {
            ports {
                i2c_in: I2C in
            }
        }
        CLOUD:  block(shape: cloud,    label: "Cloud API")
        RADIO:  block(shape: antenna,  label: "LTE") {
            ports {
                feed: passive @1
            }
        }
        STORE:  block(shape: database, label: "History DB")
    }

    connections {
        MCU.i2c_out == TEMP.i2c_in
    }
}
```

`MCU` と `TEMP` はバンドルポートを公開して、「この 2 チップは I2C で話す」という意図を保ちつつ図を抽象的にキープしています。`CLOUD`、`RADIO`、`STORE` はピンレスのプレースホルダのままで、今すぐ詳細を詰めなくても意図だけ伝えられます。

---

## 10. フローチャート -- 電源投入シーケンス

フローチャートは回路ではなく *振る舞い* をモデル化します。各ステップは `flow_node(shape: ..., label: ...)` で、エッジは専用の `flow { }` ブロックに書き、`->{yes}` / `->{no}` のようなラベルを付けられます。

`examples/flow-chart-power-on.aelm` と同じパターンです。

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

`OK` の判定はラベル付き矢印で分岐します。`WAIT` が `SELFTEST` に戻ることで、疑似コードに隠れがちなリトライループが図として明示されます。

---

## 11. 混在階層 -- 回路＋ブロック＋フロー

AELM は実電気部品・抽象ブロック・フローチャートノードを同一モジュールに置くことを許容します。レイアウトエンジンは各インスタンスを適切なレーン（electrical / block / flow）に割り当てます。ソース：`examples/mixed-hierarchy.aelm`。

```aelm
part Resistor {
    pins {
        a: passive @1
        b: passive @2
    }
    symbol: resistor
}

module MixedHierarchy {
    stereotype: block_diagram

    instances {
        // 従来の回路部品
        R1: Resistor

        // ブロック図の抽象シェイプ
        MCU:  block(shape: rect,         label: "MCU")
        MEM:  block(shape: rounded_rect, label: "Memory")
        BUS:  block(shape: hexagon,      label: "Bus")

        // フローチャートのノード
        BOOT: flow_node(shape: start,   label: "Boot")
        INIT: flow_node(shape: process, label: "Init Peripherals")
        IDLE: flow_node(shape: end,     label: "Idle Loop")
    }

    connections {
        R1.a -> R1.b          // 電気のみ
    }

    flow {
        BOOT -> INIT -> IDLE  // フローのみ
    }
}
```

ファームウェアの振る舞いをそれが動くハードウェアと並べてドキュメント化する場合や、レガシーなブロック図をサブシステム単位で実回路図に段階移行する場合に使える構成です。

---

## 関連ページ

- [DSL 概要](DSL-Overview) -- 言語リファレンス全体
- [DSL パート定義](DSL-Part-Definition) -- カスタムパートの定義方法
- [DSL モジュール定義](DSL-Module-Definition) -- モジュール構文とポート
- [DSL コネクション](DSL-Connections) -- 接続構文とネットラベル
- [DSL ブロック図・フロー図](DSL-Block-Diagram) -- `block()` / `flow_node()` / `stereotype:`
- [DSL ポートバンドル](DSL-Port-Bundle) -- `bundle { }` と `==` 演算子
- [DSL 配置ヒント](DSL-Placement-Hints) -- `place:` と `rot:` の構文
- [標準ライブラリ パーツ](Stdlib-Parts) -- 標準ライブラリコンポーネント
- [はじめに](Getting-Started) -- AELM の最初の一歩
