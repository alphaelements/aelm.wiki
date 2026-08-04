# DRC ルール

> :book: [English version](en-DRC-Rules)

デザインルールチェック（DRC）システムは、AELM の回路の正しさを自動的に検証します。DRC はパース時および保存のたびに実行され、VSCode エディタ内でインライン診断として即座にフィードバックを提供します。ルールは**エラー**（修正必須）と**警告**（アドバイザリー）に分類されます。

## 概要

DRC はパーサーが生成したネットリストを分析し、電気的な違反、命名の競合、設定の不足をチェックします。各ルールには一意のコード（例：`DRC-E001`）があり、診断パネルに表示されるため、原因と解決方法を簡単に検索できます。

- **エラールール（E コード）** は回路が有効と見なされることを阻止します。レンダリングやエクスポートの前に解決する必要があります。
- **警告ルール（W コード）** は意図的である可能性のある潜在的な問題をフラグします。レンダリングをブロックしませんが、確認が必要です。

## エラールール（E コード）

エラールールは修正が必要な明確な問題を示します。

| コード | 重大度 | 説明 | トリガー |
|------|----------|-------------|---------|
| DRC-E001 | 警告 | 未接続ピン | ピンが接続されておらず、`nc:` で抑制されていない |
| DRC-E002 | エラー | サプライピンがサプライネットに未接続 | サプライピン（power または ground タイプ）がいずれの電源・グラウンドネットにも接続されていない |
| DRC-E004 | エラー | 出力同士の競合 | 2つの出力ピンが同じネットに接続されている |
| DRC-E005 | エラー | ドライブされていない入力 | 入力ピンがどの出力からもドライブされていない |
| DRC-E006 | エラー | プルアップなしのオープンコレクタ | オープンコレクタピンにプルアップ抵抗がない |
| DRC-E007 | エラー | インスタンス名の重複 | 同じインスタンス名がモジュール内で2回使用されている |

## 警告ルール（W コード）

警告ルールは意図的である可能性があるが確認が必要な状態をフラグします。

| コード | 重大度 | 説明 | トリガー |
|------|----------|-------------|---------|
| DRC-W001 | 警告 | フローティング双方向ピン | 双方向ピンが接続されているがドライブされていない |
| DRC-W002 | 警告 | サプライソースのないサプライネット | サプライネット（power または ground タイプ）が宣言されているがサプライタイプのピンが接続されていない |
| DRC-W003 | 警告 | オープンコレクタ注意 | 明示的なプルアップ構成のないオープンコレクタ |
| DRC-W004 | 警告 | NoConnect ピンに接続あり | `no_connect` とマークされたピンに配線がある |
| DRC-W005 | 警告 | 大文字小文字が類似したラベル | ラベルが大文字小文字のみ異なる（例：`vcc` と `VCC`） |
| DRC-W006 | 警告 | パラメータ値の欠落 | 必須パラメータに値もデフォルトもない |

## DRC の抑制

特定の DRC ルールは、`drc-ignore` コメントを使用してインスタンス単位で抑制できます。診断をトリガーするインスタンスまたは接続の直前にコメントを配置します：

```
// 特定のルールをこのインスタンスで抑制:
// drc-ignore: DRC-E001, DRC-W005
```

**重要**: 抑制はインスタンス単位であり、グローバルではありません。各抑制コメントは次のステートメントにのみ適用されます。これにより、違反が設計全体で暗黙的に隠されるのではなく、意図的に認識されていることが保証されます。

## DRC 設定

DRC の動作は `.aproj` プロジェクトファイルで設定します。各ルールカテゴリは個別に有効・無効を切り替えられます：

```
drc {
    check_unconnected: true    // DRC-E001
    check_power: true          // DRC-E002, W002
    check_type_mismatch: true  // DRC-E004, E005, E006
    check_naming: true         // DRC-E007, DRC-W005
    check_params: true         // DRC-W006
}
```

すべてのチェックはデフォルトで有効です。カテゴリを無効にすると、そのカテゴリ内のすべてのルールが抑制されます。

## 例

### DRC-E001: 未接続ピン

**違反** -- `R1` のピン `p2` が接続されておらず、抑制もされていない：

```
// BAD: pin p2 is unconnected
module Bad {
    instances {
        R1: Resistor(value: 10k)
    }
    connections {
        // Only p1 is connected, p2 floats
    }
}
```

**修正（方法1）** -- ピンを接続する：

```
// GOOD: all pins connected
module Good {
    instances {
        R1: Resistor(value: 10k)
        R2: Resistor(value: 4.7k)
    }
    connections {
        R1.p2 -> R2.p1
    }
}
```

**修正（方法2）** -- 意図的に未接続にするピンは `nc:` ヒントで抑制する：

```
// GOOD: nc: suppresses DRC-E001 for specific pins
module Good {
    instances {
        U1: MCU nc: [gpio5, gpio6]   // この2ピンは意図的に未使用
        ANT1: Antenna nc: all        // 全ピンを抑制（機械的パーツ等）
    }
    connections {
        // U1.gpio5, U1.gpio6 は配線不要
    }
}
```

`nc: all` はインスタンスの全ピンの警告を抑制する。`nc: [pin1, pin2]` はピン名を指定して個別に抑制する。ブラケット内では LSP がピン名の補完を提供する。

### DRC-E004: 出力同士の競合

**違反** -- 2つの出力ピンが同じネット上でショートしている：

```
// BAD: two outputs on same net
module Bad {
    instances {
        U1: Buffer
        U2: Buffer
    }
    connections {
        U1.out -> U2.out   // Two outputs shorted!
    }
}
```

**修正** -- 出力を別々のネットにルーティングするか、マルチプレクサを使用する：

```
// GOOD: outputs on separate nets
module Good {
    instances {
        U1: Buffer
        U2: Buffer
        MUX1: Mux2to1
    }
    connections {
        U1.out -> MUX1.a
        U2.out -> MUX1.b
    }
}
```

### DRC-E005: ドライブされていない入力

**違反** -- 入力ピンにドライブする出力がない：

```
// BAD: input not driven
module Bad {
    instances {
        U1: Buffer
    }
    connections {
        // U1.in has no driver
        U1.out -> net_out
    }
}
```

**修正** -- 入力をドライブソースに接続する：

```
// GOOD: input driven by module port
module Good {
    ports {
        sig_in: input
    }
    instances {
        U1: Buffer
    }
    connections {
        sig_in -> U1.in
        U1.out -> net_out
    }
}
```

### DRC-E006: プルアップなしのオープンコレクタ

**違反** -- オープンコレクタ出力のネットにプルアップ抵抗がない：

```
// BAD: open collector without pull-up
module Bad {
    instances {
        U1: Comparator  // output is open collector
    }
    connections {
        U1.out -> net_signal
    }
}
```

**修正** -- ネットにプルアップ抵抗を追加する：

```
// GOOD: pull-up resistor on open collector output
module Good {
    instances {
        U1: Comparator
        R_PU: Resistor(value: 10k)
    }
    connections {
        U1.out -> R_PU.p1
        R_PU.p2 -> VCC
    }
}
```

## 電気タイプの互換性

以下の表は、どのピンタイプが合法的に相互接続できるかを示しています。チェックマークは有効な接続を、X は DRC 違反を示します。

| | 入力 | 出力 | 双方向 | パッシブ | 電源 | グランド | オープンコレクタ | オープンエミッタ |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **入力** | -- | OK | OK | OK | -- | -- | OK | OK |
| **出力** | OK | X (E004) | OK | OK | -- | -- | X (E004) | X (E004) |
| **双方向** | OK | OK | OK | OK | -- | -- | OK | OK |
| **パッシブ** | OK | OK | OK | OK | OK | OK | OK | OK |
| **電源** | -- | -- | -- | OK | OK | OK | -- | -- |
| **グランド** | -- | -- | -- | OK | OK | OK | -- | -- |
| **オープンコレクタ** | OK | X (E004) | OK | OK | -- | -- | OK | -- |
| **オープンエミッタ** | OK | X (E004) | OK | OK | -- | -- | -- | OK |

- `OK` = 有効な接続
- `X (コード)` = 指定コードの DRC エラー
- `--` = 該当なし、または明示的なネットタイプが必要

> **PowerとGroundはどちらもサプライタイプです。** `power` タイプのピンは `ground` タイプのネットに接続しても（逆も同様）DRC-E002 は発生しません。`power` と `ground` の区別はレンダリング専用（グリフ選択とバスレールの上下配置）です。詳細は以下の[サプライピンモデル](#supply-pin-model)を参照してください。

## サプライピンモデル {#supply-pin-model}

`.alib` のパーツ定義で `power` または `ground` タイプとして宣言されたピンをまとめて**サプライピン**と呼びます。DRC レベルでは、両タイプは同一に扱われます。

- サプライピンは、極性に関わらず**いずれか**のサプライネット（`power` タイプまたは `ground` タイプのネット）に接続していれば有効です。
- 例：オペアンプの `vcc: power @4` ピンが `GND` ラベルのネットに接続されていても DRC-E002 は発生しません。`VCC` も `GND` もどちらもサプライネットです。
- `power` と `ground` の区別は IR に保持されますが、それは**レンダリング専用**です。`power` ピンは VCC フラググリフで上バスレールに、`ground` ピンは GND フラググリフで下バスレールに描画されます。
- DRC-E002 が発生するのは、サプライピンがどのサプライネットにも**まったく接続されていない**場合のみです。

この設計により、V− を GND に接続するスプリットレールのオペアンプなど、柔軟な電源構成を DRC の極性制約なしに扱えます。

## ブロック図ルール

ブロック図固有の DRC ルールは `block(...)` インスタンスとコネクタの構造的な妥当性を検証します。デフォルトで有効であり、DRC 設定の `check_block_diagram` と `check_connectors` で個別に無効化できます。

### E_BD_005: display ネスト子の接続参照

**重要度**: エラー

`display {}` 内の便宜表示ネスト子を `connections {}` や `bundles {}` のエンドポイントとして使用することはできません。display ネストは表示専用であり、実接続には型参照によるドリルダウンが必要です。

```
// NG: INNER は display 子
SYS: block(shape: rect) {
    display {
        INNER: block(shape: rect) place: (1, 1)
    }
} place: (0, 0)

connections {
    INNER.data -> EXT.data   // E_BD_005!
}
```

### E_BD_006: ブロック / フローノードの回転・ミラー

**重要度**: エラー

`block(...)` と `flow_node(...)` プリミティブはブロック図の抽象化において方向固定です。`rot:` と `mirror:` は視覚的効果がなく、パース時にリジェクトされます。レイアウトには `place:` を使用してください。

### W_BD_104: ブロックポート未接続

**重要度**: 警告

`ports {}` で宣言されたブロックポートが `connections {}` や `bundles {}` で参照されていない場合に警告します。ブロック図は設計途中の俯瞰図としても使われるため、エラーではなく警告です。

```
// W_BD_104: uart と i2c が未接続
MCU: block(shape: rect) {
    ports {
        spi: bidirectional inout
        uart: bidirectional inout
        i2c: bidirectional inout
    }
} place: (0, 0)

connections {
    MCU.spi -> FLASH.spi  // spi のみ接続
}
```

## コネクタルール

| コード | 重要度 | 説明 |
|------|----------|-------------|
| E_CN_002 | エラー | 階層横断でのコネクタ tag 重複 |
| E_CN_003 | エラー | 既にメイト済み（1 コネクタ = 1 メイト） |
| E_CN_004 | エラー | `<=>` 対象の tag が未定義または未 expose |
| W_CN_101 | 警告 | メイトコネクタ間の信号名不一致 |
| W_CN_102 | 警告 | メイトコネクタ間の信号方向不整合 |
| W_CN_104 | 警告 | 宙ぶらりんコネクタ（expose も mate もなし） |

### W_CN_104: 宙ぶらりんコネクタ

**重要度**: 警告

`expose {}` も `<=>` メイトもないコネクタはモジュール外部から到達不可能です。純粋に内部用であれば、宣言の削除を検討してください。

## DRC 設定（拡張）

```
drc {
    check_unconnected: true      // DRC-E001
    check_power: true            // DRC-E002, W002
    check_type_mismatch: true    // DRC-E004, E005, E006
    check_naming: true           // DRC-E007, DRC-W005
    check_params: true           // DRC-W006
    check_block_diagram: true    // E_BD_005, W_BD_104
    check_connectors: true       // E_CN_002..004, W_CN_101..104
}
```

---

## 関連項目

- [DSL 接続](DSL-Connections) -- 接続構文リファレンス
- [DSL モジュール定義](DSL-Module-Definition) -- ポートとインスタンスを含むモジュール構造
- [DSL パーツ定義](DSL-Part-Definition) -- ピンタイプを含むパーツ定義
