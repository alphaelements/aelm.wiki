> 📖 [English version here](en-Symbol-Authoring)

# カスタムシンボルの記述

AELM は標準で 35 以上の組み込みシンボルテンプレートを備えており、一般的な回路図記号はほぼカバーしている。しかしベンダー固有のロゴ、独自形状のリレー、変形ブザーなど、組み込みに含まれない図形が必要な場合は、`.alib` / `.aelm` ファイル内に **`symbol {}` ブロック** を直接書くことで新しいシンボルを定義できる。記述したジオメトリは parse 時に検証され、組み込みシンボルと同じパイプラインで描画される。

> 設計仕様の正本は [`BD-Symbol-Authoring`](https://gitlab.home:8888/apro/eda/aelm/-/blob/main/wiki/Specification/BD-Symbol-Authoring.md) を参照。

---

## §1 最短例

```aelm
symbol MyZigResistor {
    pins {
        p1: (-0.5, 0) direction: left  pin_length: 0.5
        p2: ( 0.5, 0) direction: right pin_length: 0.5
    }
    draw {
        line (-0.5, 0) -> (0.5, 0)
        polyline (-0.5, 0) (-0.3, 0.2) (-0.1, -0.2) (0.1, 0.2) (0.3, -0.2) (0.5, 0)
    }
    label_anchor: (0, -0.8) anchor: center
}

part CustomResistor {
    params { value: Ohm = 10k }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: MyZigResistor
}
```

`CustomResistor` を instance すれば、どこでもこのジグザグボディで描画される。

---

## §2 ブロック構造

`symbol {}` ブロックは以下の順序で 3 セクションを持つ:

```
symbol <Name> {
    pins { ... }        // 必須
    draw { ... }        // 必須
    label_anchor: ...   // オプション
}
```

- `<Name>` は `PascalCase` または `snake_case`。組み込み名との衝突は `E_SYM_007` で拒否される。
- `pins` は最低 1 つのピン必須。
- `draw` は最低 1 つのプリミティブ必須。
- `label_anchor` はリファレンスデジグネータ（`R1`, `U1` 等）の表示位置を上書き。

`symbol` はトップレベル宣言で、`use` / `part` / `module` と並べて配置できる。

---

## §3 ピン宣言

```
<pin_name> : ( <x>, <y> ) direction: <left|right|up|down> [pin_length: <n>] [show_label: <bool>]
```

- **position** — ピンがシンボル本体に接する位置の座標。
- **direction** — スタブが本体から**外向き**に伸びる方向。AELM 全 built-in が採用している慣例。本体左辺のピンは `direction: left`。
- **`pin_length`** — スタブの長さ（grid 単位）。省略時 1.0。
- **`show_label`** — ピン名ラベルを描画するか。省略時 `true`。

配線接続点は `position + direction × pin_length`。この先端は**integer grid 上**に落ちる必要があり、満たさない場合は `E_SYM_003` で拒否される。

組み込みシンボルは本体端のピン位置を `±0.5` 等の半 grid 座標に置き、`pin_length: 0.5` で grid に到達させる。カスタムでも同じパターンが最も簡潔。

---

## §4 描画プリミティブ

内部 `DrawCommand` enum と 1:1 に対応する 7 種のプリミティブを記述できる。

### `line`
```
line ( x1, y1 ) -> ( x2, y2 )
```

### `rect`
```
rect ( x, y ) width <w> height <h>
rect ( x, y ) width <w> height <h> stroke_width <sw>
```

### `circle`
```
circle center ( x, y ) radius <r>
circle center ( x, y ) radius <r> filled
```

### `arc`
```
arc center ( x, y ) radius <r> start <deg> sweep <deg>
```
- `start` は +X 軸を 0° として反時計回りに増加。
- `sweep` は正で反時計回り、負で時計回り。

### `polyline`
```
polyline ( x1, y1 ) ( x2, y2 ) ...
```

### `filled_polygon`
```
filled_polygon ( x1, y1 ) ( x2, y2 ) ( x3, y3 ) ...
```
最低 3 点必要。

### `text`
```
text "文字列" at ( x, y ) size <s> anchor <left|center|right>
```
`content` は純粋な文字列リテラルのみ。式・変数・補間は不可。

座標は整数・小数いずれも可。負値も可。

---

## §5 Label Anchor

リファレンスデジグネータの表示位置を指定:

```
label_anchor: ( 0, -0.8 ) anchor: center
```

- `position` はローカル grid 単位。
- `anchor` は水平整列（`left` / `center` / `right`）。

省略時は bounding box の外側にデフォルト位置が自動決定される。

---

## §6 検証ルール

全ルールは parse 時に適用される。エラーは該当シンボルを捨て、警告は残す。

| コード | 重要度 | ルール |
|--------|--------|--------|
| `E_SYM_002` | Error | 同一シンボル内でピン位置が重複 |
| `E_SYM_003` | Error | ピンの stub 端点（`position + direction × pin_length`）が integer grid 上にない |
| `E_SYM_004` | Error | 同一シンボル内でピン名が重複 |
| `E_SYM_005` | Error | `draw {}` ブロックが空 |
| `E_SYM_006` | Error | `pins {}` ブロックが空 |
| `E_SYM_007` | Error | シンボル名が組み込みテンプレートと衝突 |
| `E_SYM_008` | Error | 同一ファイル内で複数のカスタムシンボルが同名 |
| `W_SYM_001` | Warning | ピンが draw commands の bounding box 外にある |
| `W_SYM_002` | Warning | `draw` ブロック内のコマンドが 1 つのみ（情報量が少ない） |

修正は通常ローカルで済む: `pin_length` を調整して stub を grid に合わせる、衝突しているシンボル名をリネームする、`draw` コマンドを追加して bbox を広げる、など。

---

## §7 ライブラリのパッケージング

配布可能なライブラリは `.alib` 群 + ライセンスを束ねたディレクトリ。各 `.alib`
は consumer 側で semver チェックできるよう `library {}` メタデータを冒頭に
置く（#134-P3）:

```
my-aelm-library/
├── README.md
├── LICENSE                     (MIT / Apache-2.0 推奨)
├── parts/
│   ├── symbols.alib            # symbol {} 宣言 + library {} ヘッダ
│   └── parts.alib              # symbol を参照する part {} バインディング
└── examples/
    └── demo.aelm               # consumer が描画可能なサンプル
```

`.aproj` でライブラリのディレクトリをパス登録し（[DSL Project Config](ja-DSL-Project-Config) 参照）、`use "symbols.alib"` で import する。公開前に `aelm lib validate ./parts` を実行して、メタデータ欠如・グリッド外ピン・名前重複を洗い出す（[CLI リファレンス](ja-CLI-Reference.md#lib-validate-134-p3) 参照）。ベクタ編集ツールで作図する場合は `aelm lib compile vendor.svg --to-json` で変換する。

命名規則・LICENSE / README テンプレ・GitHub 公開手順・consumer 側からの取り込みは [ライブラリ配布ガイド](ja-Library-Publishing-Guide.md) にまとめてある。

本リポ内のサンプルは [`examples/custom-symbols-smoke/`](https://gitlab.home:8888/apro/eda/aelm/-/tree/main/examples/custom-symbols-smoke) にある。Option A DSL のみで一般的な 10 部品を再実装している。

---

## §8 Tips

- 本体図形は **スタブの根元まで含めて描画する**（2端子部品なら `line (-0.5, 0) -> (0.5, 0)` を入れる）。意図が明示され、`W_SYM_001` も抑えられる。
- `pin_length >= 0.5` を維持する。0 だと wire が本体を貫通し、SVG 上でショートに見える。
- シンボル内の `text` は非対話の静的テキスト。op-amp の `+` / `−` 等の内部ラベルに最適。
- ライブラリ `.alib` 編集の hot reload は `#134-P3` で実装済み。LSP は watched な `.aproj` / `.alib` 変更時に diagnostic を再発行するため、エディタを再起動せずに保存と同時に反映される。

---

最終更新: 2026-04-18
