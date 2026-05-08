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

## 数式埋め込み (`$...$`)

ノート本文中の `$expr$` は同梱の KaTeX 相当タイプセッタ経由で組版されます。分数の縦組み、根号の自動拡大、大型演算子の上下添字、行列、アクセントなどがそのまま通り、メモカードは横方向だけでなく **縦方向** にも自動で拡張して数式を完全に内包します。

```
notes {
    N_DIV: note "$V_{out} = V_{in} \cdot \frac{R_2}{R_1 + R_2}$"
        place: (0, 0)  style { font_size: 1.8; }

    N_FILTER: note "$f_c = \frac{1}{2\pi RC}$"
        place: (0, -6) style { font_size: 1.8; }

    N_MIXED: note "Stored: $E = \frac{1}{2} CV^2$"
        place: (0, -12) style { font_size: 1.8; }
}
```

複数行ブラケットブロックでは各行の高さが独立に伸びるため、背の高い数式が上下の行を潰すことはありません。

### 対応コマンド

EDA / 物理 / 制御系のドキュメントで頻出する KaTeX コマンドセットを網羅しています：

| カテゴリ | 例 |
|---|---|
| 代数 | `\frac{a}{b}`, `\sqrt{...}`, `^`, `_`, `\pm`, `\cdot`, `\binom{n}{k}` |
| 微分 | `\frac{d}{dx}`, `\frac{\partial^2 u}{\partial t^2}`, `\nabla`, `\dot{x}`, `\ddot{x}` |
| 積分 | `\int_a^b`, `\oint_C`, `\iint_S`, `\iiint_V` |
| 級数 / 極限 | `\sum_{k=0}^{N-1}`, `\prod_{i=1}^n`, `\lim_{x \to 0}`, `\infty` |
| 線形代数 | `\begin{pmatrix} ... \end{pmatrix}`, `bmatrix`, `vmatrix` (行列式), `\det` |
| 場合分け / 連立 | `\begin{cases} ... \end{cases}`, `\begin{aligned} ... \end{aligned}` |
| ギリシャ文字 | `\alpha \beta \gamma ... \omega`, `\Gamma \Delta ... \Omega` |
| ベクトル / アクセント | `\vec{v}`, `\hat{x}`, `\bar{x}`, `\widehat{ABC}`, `\widetilde{ABC}` |
| 関係子 | `=`, `\approx`, `\propto`, `\leq`, `\geq`, `\neq`, `\equiv`, `\cong` |
| 集合 / 論理 | `\in`, `\subseteq`, `\cup`, `\cap`, `\setminus`, `\forall`, `\exists`, `\implies` |
| 数体集合 | `\mathbb{R}`, `\mathbb{Z}`, `\mathbb{N}`, `\mathcal{L}` |
| 区切り記号 | `\langle`, `\rangle`, `\left| ... \right|`, 自動拡大 `\left( ... \right)` |
| 数式中のテキスト | `\text{if } n \in \mathbb{N}` |

`examples/math-showcase.aelm` に上記すべてのカテゴリを網羅したサンプルがあります。

### 記述ルール

- aelm の文字列リテラルはバックスラッシュエスケープを処理しないため、LaTeX コマンドは `\` を 1 個でそのまま書きます（`"$\frac{1}{2}$"` 〇、`"$\\frac{1}{2}$"` ✗）。
- `$` は数式フェンスです。式の中ではエスケープ不要。閉じ忘れの単独 `$` はプレーンテキストとして扱われます。
- パース失敗時は `$expr$` のリテラルがそのまま描画されるので、何が拒否されたか作者にわかります（周辺ノート本文は失われません）。
- フラグメントの色・太さ・フォントサイズはノートの解決済みスタイルから引き継がれます。`style { fill: "#1860a0"; font_size: 2.0; }` は周辺テキストと同じく数式グリフにも適用されます。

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
