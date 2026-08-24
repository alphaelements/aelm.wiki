# DSL フィールド表示（`fields {}`）

> :book: [English version here](en-DSL-Fields)

`fields {}` は、インスタンスについて回路図上に何を表示するか
（デジグネータ、値、パーツ型名、MPN、カスタムメタデータキー等）と、
それぞれを**どこに・どのように**表示するかを制御する。パーツ定義側で
ライブラリデフォルトとして1度宣言し、インスタンス側で任意にオーバーライド
できる。

## 標準フィールド

すべてのインスタンスが暗黙的に持つフィールド。`fields {}` ブロック内で
宣言なしに参照できる：

| フィールドID | ソース | 表示デフォルト | 説明 |
|-------------|--------|-------------|------|
| `designator` | インスタンス名（net-tap はバインドされたネット名） | visible | R1, U1, GND 等 |
| `value` | `value` パラメータ、なければ第1パラメータ | visible。**ただし `symbol:` テンプレートが `ic` の場合は hidden** | 10k, 100n 等 |
| `type_name` | パーツ/インスタンスの型名 | hidden | Resistor, TK15A20D 等 |
| `footprint` | `footprints { default: ... }` | hidden | 0603, SOT-23 等 |
| `mpn` | `metadata { mpn: ... }` | hidden | メーカー型番 |
| `manufacturer` | `metadata { manufacturer: ... }` | hidden | メーカー名 |
| `datasheet` | `metadata { datasheet: ... }` | hidden | データシート URL |
| `description` | `metadata { description: ... }` | hidden | 部品説明文 |

`metadata { ... }` 内のそれ以外のキーは自動的に**カスタムフィールド**
として利用可能（`fields {}` で明示的に visible にするまで hidden）。
`params {}` の `value` 以外の値も同様に名前で参照できる。

## パーツ定義側のデフォルト

```
part TK15A20D {
    pins { drain: passive @1  gate: passive @2  source: passive @3 }
    symbol: transistor_nmos_enh
    metadata {
        mpn: "TK15A20D"
        manufacturer: "Toshiba"
        rating: "200V/15A"            // カスタムフィールド（自由キー）
    }
    fields {
        designator: { visible: true, offset: (3, -1), anchor: left_bottom }
        value:      { visible: false }
        type_name:  { visible: true, offset: (3, 1), anchor: left_top, font_size: 1.5 }
        mpn:        { visible: true, offset: (3, 2), anchor: left_top }
        rating:     { visible: true, offset: (3, 3), anchor: left_top, font_size: 1.2 }
    }
}
```

## フィールドプロパティ

| プロパティ | 型 | デフォルト | 説明 |
|-----------|-----|----------|------|
| `visible` | bool | フィールド依存（上表参照） | 表示/非表示 |
| `offset` | `(dx, dy)` | 自動配置 | シンボル原点からのグリッド単位オフセット（シンボルローカル、ミラー/回転に追従） |
| `anchor` | enum | `middle` | テキストアンカー — 9方向ショートハンド（下記）または水平単独指定（`left`/`middle`/`right`） |
| `v_anchor` | enum | `middle` | 垂直テキストアンカーの単独指定: `top` / `middle` / `baseline` / `bottom`（水平単独 `anchor` と併用） |
| `font_size` | 数値 (mm) | スタイルデフォルト (1.8mm) | フォントサイズ |
| `font_weight` | `normal` \| `bold` | `normal` | フォントの太さ |
| `rotation` | 数値 (deg) | 0 | テキスト回転角 |
| `color` | 16進カラー | スタイルの `font_color` | テキスト色 |
| `format` | 文字列 | なし | `${field_id}` テンプレート（下記） |

> **注意**: ここでの `anchor` は**テキストの基準点**（SVG の
> `text-anchor` 相当）。シンボルの名札位置を指す `label_anchor`（symbol
> template のプロパティ）や、`place:` の配置基準とは別物なので混同しない。

## アンカーショートハンド（9方向）

`anchor` プロパティ1つで水平・垂直の両アンカーを同時指定する：

```
anchor: left_top       ┌──テキスト
anchor: middle_top       テキスト（上端中央）
anchor: right_top                テキスト──┐

anchor: left           ├──テキスト
anchor: middle           テキスト（中央）
anchor: right                    テキスト──┤

anchor: left_bottom    └──テキスト
anchor: middle_bottom    テキスト（下端中央）
anchor: right_bottom             テキスト──┘
```

| ショートハンド | H anchor | V anchor |
|-------------|----------|----------|
| `left_top` | left | top |
| `left`（= `left_middle`） | left | middle |
| `left_bottom` | left | bottom |
| `middle_top` | middle | top |
| `middle`（= `middle_middle`） | middle | middle |
| `middle_bottom` | middle | bottom |
| `right_top` | right | top |
| `right`（= `right_middle`） | right | middle |
| `right_bottom` | right | bottom |

`left`, `middle`, `right` 単独指定の場合、`v_anchor` はデフォルトで
`middle`。明示的に `v_anchor` を指定すると上書きされる（後方互換のため）。
`baseline` が必要な場合は `anchor: left` + `v_anchor: baseline` のように
2プロパティに分けて指定する（9方向ショートハンドには baseline は含まれない）。

`offset` はシンボル原点（body center）からのグリッド単位オフセットで、
シンボルローカル座標系（インスタンス自身のミラー・回転に追従）。省略時は
自動配置（従来のデジグネータ/value配置ロジックを踏襲）。

**インタラクティブ操作**: VSCode 上でフィールドラベルを選択してドラッグ
すると `offset` に書き戻される。選択した状態でテンキー 1-9 を押すと
アンカーが切り替わる：

```
7: left_top      8: middle_top      9: right_top
4: left          5: middle          6: right
1: left_bottom   2: middle_bottom   3: right_bottom
```

## インスタンス側のオーバーライド

`instances { ... }` はインラインヒントとして同じ `fields {}` ブロックを
受け付け、プロパティ単位でパーツ定義のデフォルトを上書きする
（未指定プロパティはパーツ定義の宣言を継承し、さらにその先はビルトイン
デフォルトを継承する）：

```
instances {
    QA: TK15A20D place: (40, 40) fields {
        type_name: { visible: true }
        rating: { visible: true, offset: (5, 2) }
    }
}
```

カスケード順序（優先度の高い順）: インスタンス `fields {}` → パーツ
`fields {}` → ビルトインデフォルト。

## スタイルシートによる装飾制御

スタイルシートが制御できるのは**装飾**（`color`, `font_size`,
`font_weight`）のみ。構造プロパティ（`visible`, `offset`, `anchor`,
`format`）はスタイルシートから設定できず、`.astyle` で試みると
`W_STYLE_001` 警告が出て無視される。

```
style {
    * {
        fields.designator.color: "#333333"
        fields.designator.font_size: 2.0
        fields.value.font_weight: bold
    }

    TK15A20D {
        fields.type_name.color: "#0066cc"
        fields.type_name.font_size: 1.5
    }

    #QA {
        fields.rating.color: "#cc0000"
    }
}
```

装飾カスケード（優先度の高い順）: インスタンス `fields {}` の装飾値 →
`#instance` セレクタ → `TypeName` セレクタ → `*` セレクタ → パーツ
`fields {}` の装飾値 → エンジンデフォルト。

## フォーマット文字列

`format` プロパティで複数フィールドの生値を組み合わせた表示ができる。
展開は 1 段のみ（参照先の `format` は無視、循環は構造的に発生しない）。
参照先が空ならプレースホルダーごと省略、存在しないフィールドIDは
`W_FIELD_001` 警告を出して空文字列に置換される。

```
fields {
    detail: { visible: true, format: "${manufacturer} ${mpn} (${rating})",
              offset: (3, 3), anchor: left_top }
}
```

標準/パラメータ/メタデータのいずれの値ソースも持たず `format` のみで
存在するフィールドID（上の例の `detail`）は**仮想フィールド**——表示専用で、
`extract_bom` の出力には含まれない。

## `fields {}` vs `notes {}`

| | `fields {}` | `notes {}` |
|---|---|---|
| 用途 | 構造化された部品メタデータ | 自由テキスト注釈 |
| BOM統合 | あり（`extract_bom` にカスタムフィールドを含む。仮想フィールドは除外） | なし |
| カスケード | パーツ定義 → インスタンスオーバーライドで継承 | カスケードなし（各ノートは独立） |
| アンカー基準 | シンボル原点相対（`offset`, `anchor`） | 絶対 `place:`、またはピン/インスタンス/接続相対 |
| 典型用途 | MPN、定格、カスタムメーカーデータ | 設計意図、TODO、補足コメント |

「部品についてのデータ」で BOM を通じて流通させたい、かつ同一パーツの
複数インスタンス間で一貫して継承させたいテキストには `fields {}` を使う。
部品データではない自由なコメントには `notes {}` を使う。

## 互換性

`fields {}` ブロックのない既存ファイルは従来通り描画される:
`designator` は表示、`value` は `ic` テンプレートのシンボルを除き表示、
それ以外のフィールドは非表示。`metadata {}` と `notes {}` には影響しない。

## 関連ページ

- [DSL 部品定義](ja-DSL-Part-Definition) — メタデータブロック、シンボルテンプレート
- [DSL ノート](ja-DSL-Notes) — 自由テキスト注釈
- [スタイルリファレンス](ja-Style-Reference) — スタイルシートのカスケードとセレクタ
- [DSL モジュール定義](ja-DSL-Module-Definition) — インスタンス側 `fields {}` オーバーライド
