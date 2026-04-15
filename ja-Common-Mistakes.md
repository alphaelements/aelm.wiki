# よくあるミス

> :book: [English version](../en/Common-Mistakes)

Aelm 回路を記述する際に頻出するミスとその修正方法をまとめたガイドです。各セクションには関連する DRC コード、誤った例、修正済みの例を記載しています。

## 1. 電源・グランド接続の欠落

**問題**: DRC-E002 / DRC-E003 -- 電源ピンやグランドピンが電源/グランドネットに接続されていません。初心者に最も多いミスで、アクティブ部品を配置しても電源ピンの配線を忘れてしまうケースです。

```aelm
// BAD: Missing power connections
module Bad {
    instances {
        U1: OpAmp
    }
    connections {
        // No VCC/GND connected to U1.vcc and U1.vee!
    }
}

// GOOD: Power connected
module Good {
    instances {
        U1: OpAmp
        PWR: VCC
        GND1: GND
    }
    connections {
        PWR.pin -> U1.vcc
        U1.vee -> GND1.pin
    }
}
```

**ヒント**: 最初に VCC と GND のインスタンスを追加し、信号配線の前にすべての電源/グランドピンを接続しましょう。

## 2. ピン名の不一致

**問題**: 間違ったピン名を使用すると、パースエラーや未接続ピンの DRC 違反が発生します。stdlib の `Resistor` は `p1` / `p2` を使用しますが、カスタム部品定義では `a` / `b` を使用している場合があります。

```aelm
// BAD: Wrong pin name for stdlib Resistor
connections {
    U1.out -> R1.a       // Resistor has no pin named 'a'
}

// GOOD: Correct stdlib pin names
connections {
    U1.out -> R1.p1      // Resistor uses p1 and p2
}
```

**修正方法**: stdlib または `.alib` ファイルの部品定義を確認してください。VSCode エディタでは、インスタンス名にカーソルを合わせると LSP によりピン一覧が表示されます。

## 3. 配置ヒントを括弧内に記述

**問題**: `rot:` と `place:` はインスタンスレベルのヒントであり、`()` 内のパラメータではありません。括弧内に記述するとパースエラーになります。

```aelm
// BAD: rot inside params
R1: Resistor(value: 10k, rot: 90)

// GOOD: rot is a hint outside ()
R1: Resistor(value: 10k) rot: 90
```

**ルール**: `()` 内はすべて部品に渡されるパラメータです。`()` の後ろはインスタンスのレイアウトヒントです。

## 4. ピン電気タイプの誤り

**問題**: ピンの電気タイプを間違えて宣言すると、DRC の誤検知や違反の見逃しが発生します。例えば、電源ピンに `passive` を使用すると、DRC は電源接続をチェックしません。

```aelm
// BAD: Power pin declared as passive
part BadPower {
    pins {
        vcc: passive       // DRC won't enforce power net connection
    }
}

// GOOD: Correct electrical types
part GoodPower {
    pins {
        vcc: power         // DRC-E002 will fire if not on power net
        gnd: ground        // DRC-E003 will fire if not on ground net
        sig_in: input      // DRC-E005 will fire if undriven
        sig_out: output    // DRC-E004 will fire if shorted
    }
}
```

**修正方法**: 正しいタイプを使用してください。VCC ピンには `power`、GND ピンには `ground`、信号ピンには `input` / `output`、真にパッシブな素子（抵抗のリードなど）にのみ `passive` を使用します。

## 5. フローティング接続（未接続ピン）

**問題**: DRC-E001 -- 接続されておらず、`no_connect` にもマークされていないピンがあります。多ピン IC で設計上すべてのピンを使用しない場合に特に多発します。

```aelm
// BAD: Unused pins left floating
module Bad {
    instances {
        U1: QuadNand   // 14-pin IC, only 3 gates used
    }
    connections {
        // Gate D pins (U1.d_in1, U1.d_in2, U1.d_out) not connected
    }
}

// GOOD: Unused pins explicitly marked
module Good {
    instances {
        U1: QuadNand
    }
    connections {
        // ... active gate connections ...
        // drc-ignore: DRC-E001
        // Mark unused gate pins as no_connect
    }
}
```

**修正方法**: 未使用ピンを適切なネットに接続するか、`drc-ignore` コメントで意図的にフローティングであることを明示してください。

## 6. 出力同士のショート

**問題**: DRC-E004 -- 2つの出力ピンが同じネットに接続されています。実際のハードウェアでは故障の原因となる電気的競合です。

```aelm
// BAD: Two outputs shorted
module Bad {
    instances {
        U1: Buffer
        U2: Buffer
    }
    connections {
        U1.out -> U2.out   // Two outputs on same net!
    }
}

// GOOD: Use tristate or separate nets
module Good {
    instances {
        U1: TriBuffer
        U2: TriBuffer
        MUX1: Mux2to1
    }
    connections {
        U1.out -> MUX1.a
        U2.out -> MUX1.b
    }
}
```

**修正方法**: 複数のドライバが必要な場合は tristate や open_collector 出力タイプを使用するか、マルチプレクサ経由で出力を統合してください。

## 7. 回転方向の誤り

**問題**: 回転方向の理解不足により、コンポーネントが意図と逆方向に回転してしまいます。

```aelm
// Rotation is counter-clockwise (CCW) from default orientation
R1: Resistor(value: 10k) rot: 90    // 90 degrees CCW
R2: Resistor(value: 10k) rot: 270   // 270 degrees CCW (= 90 CW)
```

**ポイント**: `rot: 90` は反時計回り（CCW）に90度回転を意味します。時計回りに回転させたい場合は `rot: 270`（= 時計回り90度）を使用してください。エディタで `R` キーを押すと、回転をインタラクティブにプレビューできます。

## 8. モジュールポートの side/slot 指定漏れ

**問題**: モジュールポートに `side.slot` の配置情報がないと、そのモジュールを別のモジュール内でインスタンスとして使用した際にピン位置が予測不能になります。

```aelm
// BAD: No placement info
ports {
    inp: passive in
    outp: passive out
}

// GOOD: Explicit placement
ports {
    inp: passive in left.1
    outp: passive out right.1
}
```

**修正方法**: モジュールポートには必ず `side.slot` を指定してください。使用可能な side は `left`、`right`、`top`、`bottom` です。slot は 1 から始まる番号です。

## 9. 大文字・小文字の問題

**問題**: DRC-W005 -- 大文字小文字のみが異なるラベルがあります。Aelm は大文字小文字を区別するため、`vcc` と `VCC` は別の識別子です。微妙な接続バグの原因となります。

```aelm
// BAD: Inconsistent casing
module Bad {
    instances {
        vcc: VCC           // Instance named 'vcc' (lowercase)
    }
    connections {
        VCC.pin -> U1.vcc  // Refers to 'VCC' (uppercase) -- not the same!
    }
}

// GOOD: Consistent naming convention
module Good {
    instances {
        VCC1: VCC          // UPPER_SNAKE for instances
        GND1: GND
    }
    connections {
        VCC1.pin -> U1.vcc
        U1.vee -> GND1.pin
    }
}
```

**命名規則**: 部品/モジュールの型名には PascalCase、インスタンス名には UPPER_SNAKE_CASE、ピン名には snake_case または UPPER を使用してください。

## 関連ページ

- [DRC ルール](DRC-Rules) -- DRC ルールリファレンスと電気タイプ互換性表
- [DSL 概要](DSL-Overview) -- Aelm DSL 言語の概要
- [DSL 部品定義](DSL-Part-Definition) -- 部品とピンタイプの定義方法
- [DSL モジュール定義](DSL-Module-Definition) -- ポートとインスタンスを含むモジュール構造
- [DSL 配置ヒント](DSL-Placement-Hints) -- 回転、配置、レイアウトヒント
- [DSL 接続](DSL-Connections) -- 接続構文リファレンス
- [stdlib 部品](Stdlib-Parts) -- 標準ライブラリの部品一覧とピン名
