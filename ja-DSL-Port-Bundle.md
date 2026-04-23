> :book: [English version](en-DSL-Port-Bundle)

# DSL ポートバンドル

**バンドル**（bundle）は、関連する複数の信号（I2C なら `sda` + `scl`、UART なら `tx` + `rx` + `gnd`、電源レールなら `vcc` / `gnd` ペアなど）を 1 つの論理ポート型にまとめる仕組みです。バンドルを一度宣言すれば、それをポート型として使い、2 つのバンドル型ポートを `==` で接続できます。IR 側でバンドルは自動的に信号ごとのワイヤに展開されます。

本ページでカバーする内容：

- トップレベルの `bundle { }` 宣言
- モジュール／ブロックのポート型としての利用
- `==` バンドル接続演算子（信号ごとに展開される）
- `bundles { }` モジュールブロック（ブロック図レベルで 1 本の太線として保持される）
- マルチドロップ展開
- `bundle_marker` による `.astyle` 連携
- 診断 `E_BUNDLE_001` – `E_BUNDLE_004`

関連：[ブロック図・フロー図](ja-DSL-Block-Diagram)（バンドルポートを公開する `block()` スタブ）、[スタイルリファレンス](ja-Style-Reference)（`bundle_marker` スタイル）。

## 1. `bundle { }` 宣言

`bundle` は `.aelm` / `.alib` の **トップレベル**（`part` / `module` と同じレベル）で宣言します。PascalCase の型名と、信号と方向を列挙する `signals { }` を持ちます。

```aelm
bundle I2C {
    signals {
        sda: bidirectional
        scl: output
    }
}
```

### 1.1 信号の方向

`signals { }` 内の各信号は、標準の電気的方向のいずれかを取ります：

| 方向            | 意味                                                          |
|-----------------|---------------------------------------------------------------|
| `input`         | バンドルポートを宣言したモジュールへの入力方向                  |
| `output`        | 出力方向                                                      |
| `bidirectional` | トライステート／オープンドレイン。同士の衝突は発生しない       |
| `passive`       | 方向なし（アナログリファレンスなど）                           |
| `power`         | 信号ではなくエネルギーを運ぶ電源レール                         |
| `ground`        | グランド基準                                                  |

方向は **「当該バンドルを `in` ポートとして宣言したモジュール」に対する相対値** として評価されます。同じバンドルを `out` で宣言したモジュール側では方向が自動的に反転します。

### 1.2 スタイルブロック（省略可）

バンドル宣言には `style { }` を付けて、そのバンドル型で描画される全接続の既定ビジュアルを指定できます：

```aelm
bundle I2C {
    signals {
        sda: bidirectional
        scl: output
    }
    style {
        line_width: 2.0
        color: "#2288cc"
        bundle_marker: slash
    }
}
```

サポートキー：`line_width`, `color`, `label_position`（`start` / `middle` / `end`）, `bundle_marker`（`none` / `hash` / `slash`）, `show_signal_labels`。

これらの既定値は、レンダリング時に `.astyle` の `bundle.I2C { ... }` セレクタで上書きできます（[スタイルリファレンス](ja-Style-Reference) 参照）。

### 1.3 パラメトリックバンドル

モジュールパラメータと同じ書き方で、バンドルにもパラメータを与えられます：

```aelm
bundle PowerRail(voltage: Volt = 3.3) {
    signals {
        vcc: power
        gnd: ground
    }
}
```

## 2. ポート型としての利用

電気的ポート型（`in` / `out` / `inout`）を受け付ける位置には、バンドル型の参照も置けます。パーサは識別子がバンドル名か電気型か判別できないため、検証は IR ビルド時に行われます。

```aelm
module SensorMCU {
    ports {
        i2c_host: I2C out       // バンドルポート、出力方向
        vcc:      power in
        gnd:      ground in
    }
    // ... instances / connections
}
```

インターフェースのみの `block()` スタブでも同じことができます（[ブロック図・フロー図 §5](ja-DSL-Block-Diagram#5-実装なしブロックインターフェーススタブ)）：

```aelm
MCU: block(shape: rect, label: "MCU") {
    ports {
        i2c_bus: I2C out
    }
}
```

## 3. `==` バンドル接続演算子

`connections { }` の中で、2 つのバンドル型ポートを `->` ではなく `==` で結びます：

```aelm
connections {
    MCU.i2c_bus == SENSOR.i2c_host
}
```

IR 段階でこの 1 行は、バンドルの各信号につき 1 本ずつの `->` ワイヤに **展開** されます：

```aelm
// 展開後（概念的。再パースはしない）
MCU.i2c_bus_sda -> SENSOR.i2c_host_sda
MCU.i2c_bus_scl -> SENSOR.i2c_host_scl
```

合成されるピン名は `<bundle_port>_<signal>` の形式です。下流ステージ（ネットリスト／DRC／レンダラ）は `==` を知らず、普通のワイヤだけを見ます。

### 3.1 個別信号へのアクセス

バンドルの 1 信号だけを取り出したい場合（例：デバッグヘッダに `scl` だけ出す）は、`.signal` アクセスと `->` を併用します：

```aelm
connections {
    MCU.i2c_bus.scl -> DEBUG.pin[1]
}
```

指定した信号名がバンドル定義に含まれていない場合、`E_BUNDLE_004` が発生します。

### 3.2 `==` のチェーン

`->` と同様、`==` もチェーン可能です：

```aelm
connections {
    HOST.bus == HUB.upstream == TARGET.downstream
}
```

2 つ以上のエンドポイントが必要です（1 対の非バンドルピンに対する `==` は通常のチェーンとしてパースされるため、`==` はバンドルポート専用と考えてください）。

## 4. マルチドロップ展開

バンドル接続はマルチドロップを自然にサポートします。バンドル内の各信号はすべてのエンドポイントで共有ネットになるからです：

```aelm
connections {
    HOST.i2c == SENSOR1.i2c == SENSOR2.i2c == SENSOR3.i2c
}
```

`sda` / `scl` が 4 エンドポイント共有ネットになります。いずれかの信号が 2 か所以上で `output` 宣言されると、競合箇所で `E_BUNDLE_002` が発火します。

## 5. `bundles { }` ブロック — バンドルを 1 本の線のまま描く

`connections { }` の中で `==` を書くと信号ごとの展開が走り、レンダラには **信号数ぶんの細いワイヤが平行に並んで** 見えます。これは電気回路図を書いていて各信号ごとに配線・DRC したい場面では正しい挙動です。

一方 **ブロック図** レベルでは、作者が欲しいのは通常その逆です：バンドル全体を 1 本の太線として表現し、個別信号のワイヤは描かない。これを実現するには、同じ `==` 接続を `connections { }` ではなく、専用の `bundles { }` ブロックに書きます：

```aelm
module Top {
    stereotype: block_diagram

    instances {
        M: Master place: (0, 0)
        S: Slave  place: M.bus(6, 0)
    }

    // ブロック図レベルのバンドル接続。信号ごとに展開せず、1 本の線として保持する。
    bundles {
        M.bus == S.bus
    }
}
```

### 5.1 `bundles { }` と `connections { }` の違い

| | `connections { A.bus == B.bus }` | `bundles { A.bus == B.bus }` |
|---|---|---|
| バンドル展開パス | 実行される（信号ごとの `Wire` 接続に分割） | **スキップ**（`Bundle` 演算子のまま 1 本のリンクで保持） |
| 階層モジュールのポート | 信号ごとに平坦化（`bus_sda`, `bus_scl`） | 単一バンドルピン（`bus`）のまま保持（モジュール `stereotype:` が `block_diagram` のとき） |
| 描画されるワイヤ | 信号数ぶんの細線 | 0.4 mm の太線 1 本（バンドルスタイル：`bundle_marker` / 色を適用） |
| 下流 DRC / ネットリスト | 各信号を個別に評価 | バンドルレベルのリンクとして 1 本だけを評価（信号ごとの検証は下位階層の回路図に委ねる） |

つまり、`connections { == }` は **電気回路図** の視点、`bundles { == }` は **ブロック図** の視点です。同一ファイル内で両者を共存させることもできます。上位のブロック図モジュールはバンドルを 1 本線で描き、詳細を描く子モジュールは同じバンドルを `connections { == }` で展開できます。

### 5.2 使い分け

- **`connections { A.bus == B.bus }`**：電気回路図を書いていて、信号を個別に配線・DRC したいとき。
- **`bundles { A.bus == B.bus }`**：`stereotype: block_diagram` のモジュールで、ブロック間のバンドルを 1 本の太線として表示したいとき。ブロックの中身を実装する子モジュールは、そちらで `connections { == }` による詳細配線を持てます。

`bundles { }` の線にも、バンドル宣言側の `style { }` と `.astyle` の `bundle.I2C { ... }` セレクタが効くので、太線のスタイルがデザインシステムと揃います（`bundle_marker` / `line_width` / `color`）。

### 5.3 制限

- `bundles { }` はバンドル接続（`==`）のみ受け付けます。`->` ワイヤを `bundles { }` 内に書くとパースエラーです（電気接続は `connections { }` に書いてください）。
- 1 本の太線レンダリングは、トップモジュールが `stereotype: block_diagram` を宣言している場合に限られます。それ以外のステレオタイプでは、ワイヤレベル編集との互換性のためレジストリ側でバンドルポートが従来どおり平坦化されます。

## 6. `.astyle` 連携

`.astyle` では `bundle.{TypeName}` セレクタでバンドル型単位のビジュアルを上書きできます：

```astyle
bundle.I2C {
    stroke_color: #2288cc;
    line_width: 2.0mm;
    bundle_marker: hash;
}

bundle.PowerRail {
    stroke_color: #cc3333;
    bundle_marker: slash;
}
```

サポートキー：

| キー                | 値                                       | 効果                                        |
|---------------------|------------------------------------------|---------------------------------------------|
| `stroke_color`      | hex カラー                               | バンドル線の色                              |
| `line_width`        | 長さ（`mm`）                             | バンドル線の太さ                            |
| `bundle_marker`     | `none` / `hash` / `slash`                | バス線を示すマーカー                         |
| `label_position`    | `start` / `middle` / `end`               | バンドル型ラベルの位置                      |
| `show_signal_labels`| `true` / `false`                         | 個別信号ラベルの表示／非表示                 |

`bundle_marker: hash` を指定すると、マーカーの横に信号数 `/N` が追記されます（VHDL / Verilog 慣習に準拠）。

## 7. 診断（`E_BUNDLE_001` – `E_BUNDLE_004`）

| コード         | 重大度 | 発火条件                                                                                                      |
|----------------|--------|---------------------------------------------------------------------------------------------------------------|
| `E_BUNDLE_001` | Error  | バンドル接続の相手側にバンドル型ポートが存在しない／対応していない。                                           |
| `E_BUNDLE_002` | Error  | 展開後に方向が衝突（同一ネットに `output` 同士、`power` 同士など）。                                          |
| `E_BUNDLE_003` | Error  | `==` の両端で異なるバンドル型を参照（例：`I2C == SPI`）。                                                    |
| `E_BUNDLE_004` | Error  | `.signal` アクセスで、バンドル定義に含まれない信号名を指定。                                                 |

いずれもバンドル展開フェーズで `==` 接続のソーススパンに紐付いて発火するので、Problems パネルから該当行へ直接ジャンプできます。

## 8. 完全な例

```aelm
bundle I2C {
    signals {
        sda: bidirectional
        scl: output
    }
    style {
        line_width: 2.0
        bundle_marker: slash
    }
}

module SensorHub {
    stereotype: block_diagram

    instances {
        MCU:    block(shape: rect, label: "MCU") {
            ports {
                i2c_out: I2C out
            }
        }
        SENSOR: block(shape: sensor, label: "Temp Sensor") {
            ports {
                i2c_in:  I2C in
            }
        }
        DEBUG:  block(shape: rect, label: "Debug Header") {
            ports {
                probe: output out
            }
        }
    }

    connections {
        MCU.i2c_out == SENSOR.i2c_in       // バンドル全体
        MCU.i2c_out.scl -> DEBUG.probe     // ロジックアナライザ用に scl だけ引き出し
    }
}
```

## 9. 現状の制限

- 標準ライブラリのバンドル定義（`PowerRail` / `I2C` / `SPI` / `UART` / `CAN` / `USB2` / `Ethernet` / `ResetLine` / `ClockBus` / `DualRail`）はまだ `stdlib/` に同梱されていません。当面は自前で `bundle { }` を宣言してください。
- パラメトリックバンドルの構文は通りますが、ビルトインバンドルでの活用例はまだありません。

## 10. 関連リンク

- [ブロック図・フロー図](ja-DSL-Block-Diagram) — バンドルポートを公開する `block()` スタブ
- [接続](ja-DSL-Connections) — 電気接続演算子 `->` とその他の接続構文
- [スタイルリファレンス](ja-Style-Reference) — `bundle.{TypeName}` セレクタ
- [パンくずナビ](ja-Editor-Breadcrumb) — バンドルに対する F12 「定義に移動」
