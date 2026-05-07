# DSL ノート（Notes）

> :book: [English version here](en-DSL-Notes)

`notes` は回路図に添える注釈テキストで、電気的な動作には関与しません。DRC とルーティングは無視します。タイトル・値の説明・設計意図のメモ・サイドキャプションなどに使います。本ページは 3 形式のノートとスタイル指定、キャンバス操作、複数行の書き方をまとめます。

## 3 形式

| 形式 | 書く場所 | 位置 | 複数行 |
|---|---|---|---|
| ブロック形式（Standalone） | `notes { N1: note "..." place: (x, y) }` | 著者指定 `place:` | 可 |
| インライン (instance) | `R1: Resistor ... note: "..."` | 自動：参照指示子の上 | 不可 |
| インライン (connection) | `R1.p2 -> R2.p1 note: "..."` | 自動：ルーティングの中点 | 不可 |

`place:` 指定・複数行本文・`style { ... }` ブロックを使えるのはブロック形式のみ。インライン形式は短い、位置自動派生のラベル用。

## ブロック形式 (`notes { }`)

各ブロック形ノートは ID、本文、ヒントを宣言します：

```
notes {
    N_TITLE: note "Voltage Divider Demo"
        place: (3, -6)
        style { font_size: 2.0; font_weight: bold; }

    N_R1: note "10k pull-up"
        place: R1.p1(0, -3)
}
```

`notes { }` ブロックは必ず `module { }` の中に書きます。`.aelm` ファイルのトップレベルには置けません。

### ヒント

| ヒント | 効果 |
|---|---|
| `place: (x, y)` | グリッド単位の絶対配置 |
| `place: Inst.pin(dx, dy)` | ピン相対配置（指定ピンの世界座標からのオフセット） |
| `place: Inst(dx, dy)` | コンポーネント相対配置（インスタンス本体原点からのオフセット） |
| `rot: 0 / 90 / 180 / 270` | アンカーを中心にした時計回り回転 |
| `lock: <level>` | ノートを固定（`unlocked` / `group_locked` / `layout_locked` / `route_locked` / `full_locked`） |
| `visible: true / false` | `false` でテキスト描画を抑止し、エディタが「ここにノートがある」と表示できる小マーカーだけ残す |
| `style { ... }` | ノート個別のインラインスタイル — [Style Reference](ja-Style-Reference#note-専用-inline-スタイル) 参照 |

カードはアンカーを中心に描画されるので `place: (0, 0)` でカードの中心が世界座標 `(0, 0)` に来ます。カード内での行ごとの寄せは `text_align`（style）で指定。

## 複数行 — raw ブラケットブロック

複数行のノート本文は raw ブラケットブロックで書きます：

```
notes {
    N_MEMO: note [
        ノートは読みやすく
        詰め込み過ぎないこと
        1 行 = 1 レンダ行
    ]
        place: (0, 0)
}
```

`[ ... ]` の中：

- 各ソース行 = 1 レンダ行
- 行ごとの引用符不要、カンマ区切り不要
- 行頭・行末の whitespace は自動 trim — `notes { }` 内でブラケットブロックをインデントしても、インデントは描画テキストに混ざらない
- 開きブラケット直後 / 閉じブラケット直前の空行は drop
- 本文中に literal `]` を使う場合は `\]` でエスケープ

`"..."` 内に直接改行を書くのは grammar 層で parse error になります。複数行はブラケットブロックのみ。

## インライン形式

```
instances {
    R1: Resistor(value: 10k) place: (0, 0) note: "pull-up"
}
connections {
    R1.p2 -> R2.p1 note: "midpoint"
}
```

インラインノートは短い 1 行ラベル。インスタンス形式は参照指示子の上、コネクション形式はルーティングの中点に自動配置されます。`place:` / `rot:` / `lock:` / `style { }` は受け付けません — それらは配置可能なカードでのみ意味があります。

インライン `note: "..."` の本文中の改行は拒否されます（複数行はブロック形式を使う）。

## 表示・非表示

`visible: false` にすると IR にはノートが残るがテキストグリフの描画は抑止されます。renderer はアンカー位置に小さな灰色のメモプレースホルダを描き、エディタは「ここに非表示ノートがある」と再パース無しで提示できます。WebView の `V` キー / 右クリック「Toggle Visibility」がこのフラグを切り替えます。

## キャンバス操作

ブロック形式のノートはシンボルと同じ操作セットに対応：

| キー / ジェスチャ | 効果（選択中のノートに対して） |
|---|---|
| ドラッグ | 移動（`place:` を書き戻す） — `lock:` が `unlocked` 以外ならブロック |
| `R` | +90° 回転（`rot:` を書き戻す） |
| `L` | `unlocked` ↔ `layout_locked` のトグル |
| `Del` / `Backspace` | `<id>: note ...` ブロック全体を削除（continuation 行も含む） |
| `V` | `visible:` トグル |
| 右クリック | メニュー：Rotate / Visibility / Lock Level / Delete |

インライン形式のノートはこれらの操作を提供しません — 親インスタンス / コネクションに連動します。

## スタイルカスケード

ブロック形式のノートに適用されるスタイルは以下の順で解決（上が高優先）：

1. ノート個別の inline `style { ... }` ブロック
2. stylesheet `note { ... }` ルール（`.astyle`）
3. エンジンデフォルト（`font_size: 1.27mm`, ダークグレーのテキスト）

詳細は [Style Reference — note 専用 inline スタイル](ja-Style-Reference#note-専用-inline-スタイル) 参照。
