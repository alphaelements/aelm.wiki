> :book: [English version](en-DSL-Block-Diagram)

# DSL ブロック図・フロー図

AELM の DSL は電気回路図だけではありません。Phase 4.5 以降は同じ `.aelm` ファイル内で **ブロック図** と **フローチャート** を記述でき、実際の部品と混在させたまま、同一のレイアウト／レンダリング／LSP パイプラインに載せられます。

本ページでカバーする内容：

- レンダリングの既定値を切り替える `stereotype:` モジュールヒント
- `block()` / `flow_node()` プリミティブと、ブロックの `items { }`
- `flow { ... }` エッジブロック、`->` / `->{label}` 演算子、`Block.Item` サブアイテムエンドポイント
- 混在階層モデル（同一モジュール内での回路＋ブロック＋フロー）
- 実装なしブロック（インターフェーススタブ）
- 診断 `E_BD_001` – `E_BD_007`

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

### 2.3 内部アイテム（`items { }`）

`block()` のボディに `items { }` を書くと、ブロック内部のサブコンポーネントを列挙できます。各アイテムはラベル下の水平線（セパレータ）の下にテキスト行として描画されます。UML クラス図と同じ表現です。ブロックは全アイテムが収まるよう自動で拡大します（行数が多いほど縦に、アイテム名が長いほど横に）。

```aelm
IR: block(shape: rect, label: "aelm-ir") {
    items {
        ModuleDef
        InstanceDef
        ConnectionDef
        PinDef
    }
}
```

- 各アイテムは 1 行 1 つの裸の識別子（PascalCase / snake_case）**または** ダブルクォート文字列リテラル。
- `items { }` と `ports { }` は同じブロックボディに任意の順序で併記できます。
- アイテムは描画専用のメタデータです。ピンを生成せず、DRC にも関与しません。目的はブロックの内部構造を可視化すること、およびフローエッジのエンドポイントになること（§3.4）の 2 点です。
- アイテム行のホストとして設計されているのは矩形系シェイプ（`rect`, `rounded_rect`）のみです。他のシェイプでも行は描画されますが輪郭と揃わない場合があります。

### 2.4 背景色と角丸

`block()` には `background:`（CSS hex 色）と `corner_radius:`（グリッド単位）を指定できます。背景はブロック輪郭の背面に塗られ、角丸は矩形の四隅を丸めます。

```aelm
ANALOG: block(shape: rect, label: "Analog", background: "#cfe2f3", corner_radius: 1) {
    items {
        "ADC 12-bit"
        "DAC"
    }
}
```

- `background:` は 3 桁または 6 桁の hex 文字列（`"#cfe"` / `"#cfe2f3"`）を受け付けます。先頭の `#` は必須です。
- `corner_radius:` はグリッド単位の値で、四隅すべてに適用されます。
- タイトルはブロックボディの上部内側に描画されます（上辺の外ではありません）。そのため背景はタイトル帯を含むブロック全体に広がります。

### 2.5 便宜表示ネスト（`display { }`）

`block()` のボディに `display { }` を書くと、その中にネストした子 `block()` を宣言できます。子は親ブロックの**内部**に `place:` オフセットで描画されますが、**電気的な意味は一切持ちません**。便宜表示の子と他要素の間に接続線は引かれず、子はネットや DRC に関与しません。

```aelm
ANALOG: block(shape: rect, label: "Analog", background: "#cfe2f3") {
    display {
        ADC1: block(shape: rect, label: "ADC") place: (2, 3)
        DAC1: block(shape: rect, label: "DAC") place: (9, 3)
    }
} place: (16, 0)
```

- 便宜表示の子の `place:` オフセットは**親起点相対**です。オフセットは図全体の原点ではなく、親ブロックボディの左上から測ります。
- 親ブロックはすべての便宜表示子を収めるよう**自動スケール**します（§1 自動スケール参照）。負方向オフセットに置かれた子は親の境界を外側へ押し広げ、`W_BD_103` を発生させます。
- 便宜表示ネストは**見た目だけ**です。親とそのサブコンポーネントの実際の電気的関係を表現するには、親に*型参照*（`FOO: SubModule(...)`）を与え、接続はドリルダウン先の子図で定義します。`display { }` では決して行いません。便宜表示の子のポートに結線すると `E_BD_005` が発生します。
- ネストは任意の深さまで再帰できます（`display { }` の子がさらに `display { }` を持てます）。

### 2.6 ブロックを背景化する（`interactive: false`）

エディタ上では親ブロックが便宜表示子の*手前*に重なるため、親ボディをクリックすると（中の子ではなく）親が選択されます。親に `interactive: false` を付けると、親は**クリックスルーの背景**になります。描画は通常どおり行われますが、キャンバスのヒットテストから除外され、クリックは内部の便宜表示子に通り抜けます。

```aelm
ANALOG: block(shape: rect, label: "Analog", background: "#cfe2f3") {
    display {
        ADC1: block(shape: rect, label: "ADC") place: (2, 3)
        DAC1: block(shape: rect, label: "DAC") place: (9, 3)
    }
} place: (16, 0) interactive: false
```

- `interactive:` のデフォルトは `true` です。通常どおり選択できるブロックでは省略してください。効果があるのは `interactive: false` のときだけです。
- このヒントはインスタンスヒントの位置、つまり `{ ... }` ボディの**後**（`place:` / `lock:` と並ぶ位置）に書きます。
- WebView ではブロックの右クリックメニュー（**Toggle Interactive**）から切り替えられます。図形（figures）と同じ操作です。
- これは figures と同じオプトアウトです。クリックスルーになった非インタラクティブなブロックは（右クリック対象が無くなるため）figures 同様、ソースを編集しないと再度有効化できません。
- 便宜表示子は親の設定に関係なく常にインタラクティブです。ネスト要素はヒットテストで優先されるため、親がインタラクティブなままでも子を直接選択・ドラッグできます。

### 2.7 ブロック境界のコネクタ（`connectors { }`）

`block()` のボディに `connectors { }` ブロックを書くと、1 つ以上の `connector(...)` プリミティブを宣言できます。コネクタは、ブロック境界をまたぐ**物理コネクタ**（基板間ハーネス、外部プラグなど）を表します。境界に全信号ピンを並べる代わりに、コネクタは小さな簡略マーク（半円の「エッジコネクタ」グリフ）＋ `tag`/`label` の 1 つだけで描かれるため、図が読みやすく保たれます。

```aelm
BOARD: block(shape: rect, label: "Main Board") {
    items {
        "STM32 MCU"
    }
    connectors {
        J1: connector(tag: "J1", label: "UART") {
            signals {
                tx:  out
                rx:  in
                gnd: inout
            }
            expose { edge: right  pos: 5 }
        }
        J2: connector(tag: "J2", label: "PWR") {
            signals { vin: in  gnd: inout }
            expose { edge: left  pos: 8 }
        }
    }
} place: (4, 4)
```

**`connector(...)` の引数**

- `tag:` — 必須の文字列。物理コネクタの一意な識別子（例 `"J1"`）。tag はプロジェクト全体で一意である必要があります（メイト・伝播のルールは [§2.8](#28-コネクタのメイトと伝播connectors--j1--j2-) を参照）。
- `label:` — 任意の文字列。グリフのそばに描かれるテキスト。省略時は `tag` が使われます。

**`connector` のボディ**

- `signals { name: direction  [pin: <n>] }` — 必須。最低 1 本の信号。`direction` は `in` / `out` / `inout`。`pin: <番号>` は任意で、コネクタ筐体上の物理ピン番号を記録します（DRC が mate ペアのピン整合性を検証するのに使用）。信号集合は後段の信号名照合のため IR に保持されますが、個々の信号は上位ブロック境界には**描かれません** — 境界に出るのはコネクタの `label`（または `tag`）だけです。個別信号名はドリルダウン先で展開します（BD-Connector §8）。
- `expose { edge: <e>  pos: <n> }` — 任意。親ブロック境界のどこに簡略グリフを出すかを宣言します。
  - `edge:` は `left` / `right` / `top` / `bottom` のいずれか。
  - `pos:` は**その辺に沿った位置**で、ブロック起点（左上）からのグリッド数。1 軸のみ：`left`/`right` は縦オフセット、`top`/`bottom` は横オフセットとして使われます。
  - `expose` を省略すると、そのコネクタは図内ローカルとなり境界には何も描かれません。

**描画とサイズ**

- 半円のふくらみは辺の**外側**を向き、`tag`/`label` はブロックの**内側**に読めるよう描かれます。
- 親ブロックは、各 expose コネクタの `pos` が辺に収まるよう（グリフとラベルの余白を加えて）**自動スケール**します。コネクタを持つラベルのみのブロックは、items / display 子が無くてもコネクタに合わせてサイズが決まります。

**診断**

- `E_CN_001` — `connector(...)` に `tag:` が無い、または `signals { }` が空。
- `E_CN_005` — `expose { edge: ... }` の辺が `left` / `right` / `top` / `bottom` 以外（不正な `expose` は破棄され、レンダラには不正な辺が渡りません）。
- `W_CN_105` — 信号に `pin:` 番号が無い。コネクタの描画・mate 自体は可能だが、DRC によるピン整合チェックが効きません。
- `E_CN_007` — 同一コネクタ内で 2 つの信号が同じ `pin:` 番号を宣言している。
- `E_CN_008` — mate 同士で信号名は一致するが、`pin:` 割り当てが食い違う（同じ信号が両側で別ピンを指している）。診断は該当する `<=>` 文に貼られます。

### 2.8 コネクタのメイトと伝播（`connectors { J1 <=> J2 }`）

モジュール直下に `connectors { }` ブロックを書くと、`<=>` 演算子で 2 つの expose されたコネクタを**メイト（接続）**できます。メイトは 2 コネクタ間の物理リンク（ハーネス／ケーブル）を表し、両者の境界グリフを結ぶ 1 本の太線として描画されます。

```aelm
module Unit {
    stereotype: electrical_block
    instances {
        BOARD_A: BoardA place: (0, 0)    // 中に J1 (expose: right)
        BOARD_B: BoardB place: (40, 0)   // 中に J2 (expose: left)
    }
    connectors {
        J1 <=> J2        // J1 と J2 の物理ハーネス
    }
}
```

モジュール直下の `connectors { }` ブロックには、`<=>` メイト文とインラインの `connector(...)` 定義の両方を書けます。

**伝播モデル.** expose されたコネクタは階層を**上位へ伝播**します。子モジュールで expose されたコネクタは、その上のすべてのレイヤで子ブロックの境界に現れます ——**メイトされるまでは**。`<=>` でメイトされたコネクタは伝播を*終端*し、上位レイヤには上がりません。これは物理的事実を反映しています ── コネクタが相手側に挿された時点で、それは内部配線となり外部には出なくなるからです。

伝播は**型参照のドリルダウン**（型が別モジュールであるインスタンス）のみを辿ります。便宜表示ネスト（`display { }`）は実接続を持たないため、伝播には一切関与しません。

**ルール**

- コネクタ tag は**階層全体で一意**です ── 同じ tag を 2 箇所（別のネストでも）定義するとエラーになります。
- 1 コネクタは**高々 1 回**メイトできます ── `J1 <=> J2` の後に `J1 <=> J3` はエラーです。
- `<=>` は現レイヤで expose されている tag のみ参照できます。
- メイトされた 2 コネクタの信号集合は、名前・方向の整合がチェックされます（信号は描画されませんが整合は検証されます）。

**診断**

- `E_CN_002` — 階層をまたぐ tag の重複。
- `E_CN_003` — 既にメイト済みのコネクタを再メイト（1 コネクタ = 1 メイト違反）。
- `E_CN_004` — `<=>` が未定義／現レイヤで未 expose の tag を参照。
- `W_CN_101` — メイトした 2 コネクタの信号名集合が不一致（差分を報告）。
- `W_CN_102` — 共有する信号名の方向が不整合（例 `out` ↔ `out`）。

### 2.9 ドリルダウンと視覚差別化

ブロック図では「見た目だけのネスト」と「実体を持つ参照」を厳密に区別します。図面上でも、ブロックの種類が一目で分かるよう描き分けます。

| 状態 | DSL | 描画 | ドリルダウン |
|------|-----|------|------|
| **実装参照（解決済み）** | `AMP1: Amplifier`（型がモジュール） | 実線枠 + 右下に `≡` アイコン | 可（`F12` / `Ctrl+クリック` で子図へ） |
| **概念ブロック（葉）** | `block(shape:, label:)`（型参照なし） | 実線枠、ラベルのみ | 不可 |
| **便宜表示ネスト** | `block() { display { ... } }` | 子ブロックを内部に描画。実接続線なし | 不可（既に展開表示済み） |
| **未解決参照** | `FOO: Missing`（型が未定義） | 破線枠 + `!` 警告アイコン | 不可 |

- **実装参照**（`≡` 付き）は実際の電気的接続を持ち、その内部はドリルダウン先の下位レイヤ `.aelm` で定義します。`≡` アイコンは「この中に降りられる」ことを示します。
- **便宜表示ネスト**（`display { }`）は俯瞰のための見た目だけで、電気的ネットには参加しません。実接続は必ずドリルダウン先で記述します（[§6 便宜表示ネスト vs 実接続](#)参照）。
- 階層の**深さ制限は撤廃**され、任意深さのドリルダウンが可能です。循環参照のみ `E_HIR_001` で検出します。

詳細なドリルダウン UX（go-to-def・ステータスバー通知・アウトライン表示）は [Editor LSP §4](ja-Editor-LSP#4-定義へ移動) を参照してください。

### 2.10 ブロック枠線スタイルのカスケード（`border-style`、`stroke_width`）

ブロック枠線の太さと線種はモジュールの `style { }` ブロックで指定し、**キーごとに**次の 4 層を優先度順に解決します。

1. **個別** — ブロック自身の `#NAME { ... }` ルール
2. **グループ** — そのブロックを（`instances { }` / `display { }` で）内包するブロックの `#NAME { ... }` ルール。入れ子の場合は最も内側が優先
3. **全体** — ユニバーサル `* { ... }` ルール
4. **既定値** — 従来の枠線（`0.25` mm、実線）

| キー           | 値                                              |
|----------------|-------------------------------------------------|
| `stroke_width` | `0` より大きい数値（mm）。例: `0.5mm`            |
| `border-style` | `solid` または `dashed`                          |

```aelm
style {
    * { stroke_width: 0.4mm; }
    #POWER_DOMAIN { border-style: dashed; }   // グループ: 配下のブロックが破線枠を継承
    #LDO { stroke_width: 1mm; }               // 個別: グループの破線はそのまま
}
```

参照するのは内側 8 段までのグループです。不正な値は該当する宣言の位置に `E_BST_002` を報告して次の層に落ちます。未知のハイフン付きキーは `E_BST_001`、9 段以上のグループに入れ子になったブロックは 1 チェーンにつき 1 回 `W_BST_003` を報告します。枠線スタイルは接続や DRC 結果を変えません。

### 2.11 モノクロ既定と `.astyle` の色

`stereotype: block_diagram`（`electrical_block` も同じ）を宣言したモジュールは**グレースケール**で描画されます。枠・接続線・矢印・文字・ブロック本体は白地に黒（`--theme dark` では濃いグレー地に明るいグレーの線）で、すべての色が R = G = B です。カラーテーマ `default.astyle`（緑の配線など）は適用されません。ほかのステレオタイプ、および `stereotype: block_diagram` を宣言せずブロックを含むだけのモジュールは従来どおりです。

色は `.aelm` と同名の `.astyle`（または CLI の `--style <file>`。MCP の `render_svg` / `render_png` は `astyle_source`）で付けます。スタイルシートが名指しした要素だけがグレースケールから外れます。

```astyle
#POWER { fill_color: #ffe0b2; stroke_color: #e65100; }   // ブロック・インスタンス・グループ1つ
wire   { color: #cc0000; }                                // すべての接続線と矢印
```

| ルール                             | 色が変わるもの                                             |
|------------------------------------|------------------------------------------------------------|
| `#NAME { fill_color: #rrggbb; }`   | ブロック `NAME` の本体（内側にネストしたブロックは対象外） |
| `#NAME { stroke_color: #rrggbb; }` | ブロック `NAME` の枠線（内側にネストしたブロックは対象外） |
| `wire { color: #rrggbb; }`         | すべての接続線と矢印                                       |
| `background { color: #rrggbb; }`   | 背景                                                       |

`NAME` は図中のブロック・インスタンス・グループの名前です（ネストの深さは問いません）。色は `#RRGGBB` または `#RRGGBBAA` です。スタイルシートの誤りはスタイルシートのファイル名と行番号付きで必ず報告され、図は描画されます。

| コード      | 重大度 | 発火条件                                                                                              |
|-------------|--------|-------------------------------------------------------------------------------------------------------|
| `E050`      | Error  | スタイルシートに構文エラーがある。スタイルシート全体を使わず、グレースケールで描画。                  |
| `E051`      | Error  | 色の値が `#RRGGBB` / `#RRGGBBAA` ではない（`red`、`#12345`）。その宣言だけ飛ばし、有効な宣言は適用。 |
| `E_MON_001` | Error  | `#NAME` セレクタが `block_diagram` のどのブロック・インスタンス・グループにも該当しない。そのルールだけ飛ばし、有効なルールは適用。 |

`aelm render` は標準エラーに出力して終了コード 0、`aelm pipeline` は JSON の `diagnostics` に載せて `success: false`・終了コード 1 になります。WASM の `get_group_diagnostics_with_style`、LSP、MCP のレンダーツールも同じコードを報告します。

グレースケールの配色:

| 要素                           | ライト                            | ダーク                            |
|--------------------------------|-----------------------------------|-----------------------------------|
| 枠・接続線・矢印・ピンスタブ   | `#000000`                         | `#d8d8d8`                         |
| 文字                           | `#000000`                         | `#e6e6e6`                         |
| ブロック本体                   | `#ffffff`                         | `#ffffff`                         |
| 背景 / グリッド / サブグリッド | `#ffffff` / `#dcdcdc` / `#f0f0f0` | `#1e1e1e` / `#444444` / `#333333` |

### 2.12 ドリルダウンSVGエクスポート（`aelm export-drilldown`）

階層ブロック図（モジュール参照になっているブロック。`ALPHA_INST: Alpha`、またはファイルをまたぐ `UART: board.UartLogic`）は、モジュール階層ごとに1枚のSVGとして出力できます:

```bash
aelm export-drilldown system.aelm --out-dir out/
```

- ルートモジュールが第1階層で `out/<Root>.svg` に、モジュール参照でたどれる各モジュールは `out/<Module>.svg` に出力されます。複数のブロックから参照されるモジュールも1階層・1ファイルです。
- 上位SVGのモジュール参照ブロックは `<a id="blk-<BLOCK>" href="<Child>.svg">` で包まれます。`href` はファイル名のみなので、ディレクトリを移動・配信してもリンクは切れません。参照でないブロックと、たどれなかった参照にはリンクが付きません。
- 深度上限は固定値 16（ルートが深さ1）です。参照先不明（`E_DDN_001`）、循環（`E_DDN_002`。`A -> B -> A` の経路つき）、深さ16を超える参照（`E_DDN_003`）は、それぞれ `line:column` つきの警告として1件ずつ報告され、残りの階層は出力されます。
- 出力は決定的で、同じ入力から同じファイル名・同じバイト列が得られます。`--json` はファイル一覧・親子関係・診断を返し、MCPツール `export_drilldown` は各階層のSVG本文を添えて同じ結果を返します。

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

ブロックでないインスタンスに対してピン付きエンドポイント（`A.pin -> B`）を `flow { }` 内で書くと `E_BD_002` が発生します（§6）。

### 3.4 サブアイテムエンドポイント（`Block.Item`）

フローエッジは、ドット記法でブロック内部の個別アイテムを指すことができます。エンドポイントはそのブロックの `items { }` で宣言された行に解決され、矢印はアイテムの縦位置（ブロックの左端または右端）にアンカーされます。

```aelm
flow {
    IR.ModuleDef     -> EST.NetlistBuilder
    IR.ConnectionDef -> EST.NetlistBuilder
    IR.PinDef        -> EST.Stamper
}
```

- `Block.Item` が有効なのは `Block` が `block()` インスタンスで、かつ `Item` がその `items` に宣言済みの場合のみです。宣言されていないアイテムを参照すると `E_BD_007` が発生します（§6）。
- 左辺がブロックでないドット参照（例：部品インスタンスのピン `R1.p1`）は電気ピンとして扱われ、従来どおり `E_BD_002` が発生します。
- 裸のエンドポイント（`IR -> EST`）は従来どおりブロックの端／中心にアンカーされます。1 つの図で裸とサブアイテムのエンドポイントを混在させても問題ありません。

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

## 6. 診断（`E_BD_001` – `E_BD_007`、`E_BST_*`）

| コード     | 重大度 | 発火条件                                                                                                     |
|------------|--------|--------------------------------------------------------------------------------------------------------------|
| `E_BD_001` | Error  | `stereotype:` の値が `circuit` / `block_diagram` / `flow_chart` 以外。                                        |
| `E_BD_002` | Error  | ブロックでないインスタンスに対しピン付きエンドポイント（`A.pin -> B`）を `flow { }` 内で使用。フローエッジはインスタンス同士（または `Block.Item`）のみ接続可。 |
| `E_BD_003` | Error  | `block()` / `flow_node()` に必須の `shape:` がない、または値が空。                                            |
| `E_BD_004` | Error  | `shape:` が未知、あるいはブロック系／フロー系の語彙を逆に使用。                                                |
| `E_BD_007` | Error  | サブアイテムエンドポイント（`Block.Item`）が、そのブロックの `items { }` に宣言されていないアイテムを指している。 |
| `E_BST_001` | Error | `border-style` 以外のハイフン付きスタイルキー（例: `border-colour`）。 |
| `E_BST_002` | Error | `border-style` が `solid`/`dashed` でない、または `stroke_width` が `0` より大きい数値でない。宣言の位置に報告。 |
| `W_BST_003` | Warning | ブロックが 9 段以上のグループに入れ子。外側のグループは枠線スタイルの解決から無視される。 |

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
