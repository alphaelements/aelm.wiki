> :book: [English version](en-DSL-Block-Diagram)

# DSL ブロック図・フロー図

AELM の DSL は電気回路図だけではありません。Phase 4.5 以降は同じ `.aelm` ファイル内で **ブロック図** と **フローチャート** を記述でき、実際の部品と混在させたまま、同一のレイアウト／レンダリング／LSP パイプラインに載せられます。

本ページでカバーする内容：

- レンダリングの既定値を切り替える `stereotype:` モジュールヒント
- `block()` / `flow_node()` プリミティブ
- `flow { ... }` エッジブロックと `->` / `->{label}` 演算子
- 混在階層モデル（同一モジュール内での回路＋ブロック＋フロー）
- 実装なしブロック（インターフェーススタブ）
- 診断 `E_BD_001` – `E_BD_004`

関連：[ポートバンドル](ja-DSL-Port-Bundle)（`==` 演算子）、[シンボルテンプレート](ja-Stdlib-Symbols)（ブロック／フロー 29 シンボル）、[回路パターン](ja-Circuit-Patterns)（実行可能サンプル）。

> **⚠ 配置原則：ブロック図・フロー図も作者が明示配置する。**
> `block()` / `flow_node()` も通常インスタンスと同じく、**キー部品を絶対座標で固定 → 残りはピン相対**が正しい書き方です。詳細は [DSL 配置ヒント](ja-DSL-Placement-Hints) を参照。自動レイアウトはヒントが無いときのフォールバックに過ぎません。特にフローチャートで retry / back-branch エッジがある場合、戻り先ノードを `place:` で**下段に下ろして**中間ノードを避けるのは作者の責任です（レイアウト／ルーティングエンジンに迂回させる設計ではありません）。

## 1. `stereotype:` モジュールヒント

`stereotype:` はモジュール冒頭に置く **レンダリング既定値のヒント** です。パース／IR／レイアウトの意味論を変えることはなく（レイアウトエンジンは同じグラフを解きます）、レンダラがどのレーンと既定シェイプを優先するかを伝えるだけです。

```aelm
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

受け付ける値は 3 つ：

| 値              | 想定用途                                             | 既定レーン  |
|-----------------|------------------------------------------------------|-------------|
| `circuit`       | 従来の電気回路図（省略時のデフォルト）                 | electrical  |
| `block_diagram` | システムレベルのブロック図                            | block       |
| `flow_chart`    | フローチャート／状態遷移図                            | flow        |

`stereotype:` を省略すると `stereotype: circuit` と書いたのと同じ挙動になります。キーワードは **1 つだけ**、`instances { }` / `connections { }` / `flow { }` より前に書いてください。

## 2. `block()` プリミティブ

`block(...)` は **抽象シェイプ** のインスタンスです。部品定義なし、既定ではピンなし、電気的な振る舞いもありません。任意のラベル付き矩形が描画されるだけです。まだ（あるいは恒久的に）実部品としてモデル化しないサブシステムを描くのに使います。

### 2.1 構文

```aelm
INSTANCE_NAME: block(shape: SHAPE, label: "TEXT") [ { ports { ... } } ]
```

- `shape:` — 必須。[Symbol Templates §12.1](ja-Stdlib-Symbols#ブロック図シンボル) のいずれかのブロックシェイプ名を指定します。例：`rect`, `rounded_rect`, `hexagon`, `cloud`, `cylinder`, `server`, `actor`, `antenna`, `oscillator_block` など。
- `label:` — 省略可の文字列リテラル。ノードの表示テキストとしてシェイプ内部に描画されます（インスタンス識別子の代わりに描画）。省略時はインスタンス識別子がそのまま描画されます。識別子は `flow {}` エッジ・bundle タップ・DRC メッセージ・reverse-sync の参照名として常に保持されます。
- 通常の `part` インスタンスで使える配置ヒント（`place:`, `rot:`, `mirror:`, `anchor:`, `lock:`, インライン `style { }`）はすべて利用可能です。
- 末尾に `{ ports { ... } }` を置けば、実装なしで **インターフェース** だけ宣言できます（§4 参照）。

> **Stage 1 の制限事項（#172）**。ラベルはシェイプの固定 bbox 内に描画されます。
> シェイプより長い・多行・全角文字が多いラベルは枠をはみ出します。`\n` は
> 無視されます（1 行で連結）。bbox の自動拡張と多行ワードラップは
> #172 の Stage 2 / Stage 3 で対応予定です。

### 2.2 例

```aelm
module SystemBlockDiagram {
    stereotype: block_diagram

    instances {
        MCU:    block(shape: rect,         label: "MCU")
        MEM:    block(shape: rounded_rect, label: "Memory")
        BUS:    block(shape: hexagon,      label: "Bus")
        RADIO:  block(shape: cloud,        label: "Cloud Service")
    }
}
```

`block()` はピンを持たないため、ブロック同士はバンドルポート（§4 および [ポートバンドル](ja-DSL-Port-Bundle)）経由で、またはピンレスな `flow {}` エッジで接続するのが普通です。

## 3. `flow_node()` プリミティブと `flow { }` ブロック

`flow_node(...)` は `block()` のフローチャート版です。シェイプ名から推測することなく「これはフロー記号」「これはブロック記号」という区別が IR で保持されるよう、意図的に別プリミティブとして分けています。

### 3.1 構文

```aelm
INSTANCE_NAME: flow_node(shape: SHAPE, label: "TEXT")
```

使える `shape:` 値：`start`, `end`, `process`, `decision`, `io`, `subprocess`, `connector`, `document`, `delay`, `manual`（詳細は [Symbol Templates §12.3](ja-Stdlib-Symbols#フローチャート記号)）。

`label:` は省略可。指定時はノードの表示テキストとして描画され、省略時はインスタンス識別子が描画されます。識別子は `flow { A -> B }` エッジと DRC メッセージの参照名として常に保持されます。

> **Stage 1 の制限事項（#172）**。ブロック primitive と同じ制約：シェイプの bbox は
> 固定なので、シェイプより長いラベルは枠をはみ出します。`\n` は無視されます。
> bbox 自動拡張と多行ワードラップは Stage 2 / Stage 3 で対応予定です。

ブロック系の `shape:`（例：`rect`）を `flow_node()` で指定すると `E_BD_004` が発生します（逆も同様、§6 参照）。

### 3.2 `flow { }` ブロック

フロー遷移は **`connections { }` とは別の** 専用ブロック `flow { }` に書きます。`flow { }` 内の `->` は常にフローエッジ（電気的なワイヤではない）を意味し、`flow { }` 外の `->` は常に電気接続です。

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

### 3.3 チェーンエッジとラベル

- `A -> B -> C` — チェーンエッジ。`A -> B` と `B -> C` を書くのと等価。
- `A ->{label} B` — 直後の矢印 1 本にラベルを付与。`yes` / `no` / 任意のテキストが矢尻付近に描画されます。
- ラベルは識別子（`->{yes}`）または文字列リテラル（`->{"5 ms"}`）のどちらでも可。

`flow { }` 内でピン付きエンドポイント（`A.pin -> B`）を書くと `E_BD_002` が発生します（§6）。

## 4. 混在階層

`part`, `block()`, `flow_node()` は同じ `instances { }` 内に共存できます。レイアウトエンジンは各インスタンスを適切なレーン（electrical / block / flow）に配置し、3 レーンは視覚的に分離されつつ 1 つの座標系を共有します。

実行可能サンプルが `examples/mixed-hierarchy.aelm` にあります：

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
        R1.a -> R1.b          // 電気接続のみ
    }

    flow {
        BOOT -> INIT -> IDLE  // フローのみ
    }
}
```

## 5. 実装なしブロック（インターフェーススタブ）

`block()` インスタンスには `ports { }` ボディを添えることで、実装にコミットせずに外部インターフェースだけを宣言できます。これが **インターフェーススタブ** パターンです：

```aelm
MCU: block(shape: rect, label: "MCU") {
    ports {
        i2c_bus: I2C out
        vcc:     power in
        gnd:     ground in
    }
}
```

このスタブは：

- `connections { }` および `==` バンドル接続（[ポートバンドル](ja-DSL-Port-Bundle)）から参照可能。
- 設計時に同名の `module` / `part` 定義が**なくても** OK。LSP の F12「定義に移動」はハードエラーではなく「まだ実装がありません」ステータスを返すので、先に全体像をスケッチしてから中身を埋められます。
- 後から同名のモジュールを書けばドリルダウン対象になります（[パンくずナビ](ja-Editor-Breadcrumb) 参照）。

### 5.1 `bundles { }` でブロックをつなぐ（1 本線バンドル）

ブロック図では、2 ブロック間のバンドルを **N 本の信号線**（電気レベル展開）ではなく **1 本の太線** として描きたいのが普通です。`==` 接続を `connections { }` ではなく専用の `bundles { }` ブロックに置くと、展開をスキップできます：

```aelm
module Top {
    stereotype: block_diagram

    instances {
        MCU:    block(shape: rect,   label: "MCU")    { ports { bus: I2C out } }
        SENSOR: block(shape: sensor, label: "Sensor") { ports { bus: I2C in } }
    }

    bundles {
        MCU.bus == SENSOR.bus       // 信号 2 本ではなく、バンドル太線 1 本
    }
}
```

- `bundles { }` 内の `==` はバンドルレベルのリンクのまま保持されます。`bus_sda` / `bus_scl` のサブワイヤはルーティングされず、レンダラはバンドル宣言側の `bundle_marker` / 色で 0.4 mm 太線 1 本だけ描きます。
- 同じ接続を `connections { MCU.bus == SENSOR.bus }` と書いた場合は信号ごとに平坦化されます。こちらはバンドルの電気レイヤを編集しているときに使うべき書き方です。
- 同一モジュール内で両方を併用可能です。電気ワイヤと `flow { }` エッジは `connections { }`、ブロック図レベルのバンドル握手は `bundles { }` に書き分けてください。

比較表の詳細は [ポートバンドル §5](ja-DSL-Port-Bundle#5-bundles----バンドルを-1-本の線のまま描く) を参照。

## 6. 診断（`E_BD_001` – `E_BD_004`）

| コード     | 重大度 | 発火条件                                                                                                     |
|------------|--------|--------------------------------------------------------------------------------------------------------------|
| `E_BD_001` | Error  | `stereotype:` の値が `circuit` / `block_diagram` / `flow_chart` 以外。                                        |
| `E_BD_002` | Error  | `flow { }` 内でピン付きエンドポイント（`A.pin -> B`）を使用。フローエッジはインスタンス同士のみ接続可。      |
| `E_BD_003` | Error  | `block()` / `flow_node()` に必須の `shape:` がない、または値が空。                                            |
| `E_BD_004` | Error  | `shape:` が未知、あるいはブロック系／フロー系の語彙を逆に使用。                                                |

いずれも IR 構築時に発火し、Problems パネルや CLI `aelm check` に表示されます。DSL 側で修正してください。`E_BD_*` が残ったままのインスタンスはレンダラがスキップします。

## 7. 現状の制限

- バンドルポート経由**ではない**ピンレスな `block() -> block()` 配線はフローレーンでしか描画されません。電気的セマンティクスが必要なら、ブロックスタブに `ports { }` を付けて `==` で結線してください。
- `stereotype:` は既定値に影響するだけでレーンを強制しません。`block_diagram` モジュールでも `connections { }` を書けますし、`flow_chart` モジュールに実部品を置くこともできます。

## 8. 関連リンク

- [ポートバンドル](ja-DSL-Port-Bundle) — `bundle { }`, `==`, マルチドロップ
- [シンボルテンプレート](ja-Stdlib-Symbols) — ビルトインブロック 19＋フロー 10 シンボル
- [パンくずナビ](ja-Editor-Breadcrumb) — 階層ブロック図のドリルダウン UX
- [回路パターン](ja-Circuit-Patterns) — エンドツーエンドの例
- [モジュール定義](ja-DSL-Module-Definition) — モジュール構文の詳細
