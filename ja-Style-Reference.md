# スタイルリファレンス

> :book: [English version](en-Style-Reference)

AELM は `.astyle` スタイルシートファイルを使って回路図の外観を制御します。CSS ライクな構文で、セレクタが部品や擬似要素を対象とし、プロパティブロックで色、線幅、フォント、表示/非表示を定義します。

## ファイル構造

`.astyle` ファイルはルールの集合で構成され、各ルールはセレクタとプロパティブロックを持ちます：

```astyle
selector {
    property: value;
}
```

コメントは `//` で単一行：

```astyle
// これはコメントです
* {
    stroke_color: #333333;
}
```

## セレクタ

AELM は4種類のセレクタをサポートします：

### ユニバーサルセレクタ

`*` セレクタは回路図内のすべての部品にマッチします。

```astyle
* {
    stroke_color: #333333;
    stroke_width: 0.3mm;
}
```

### タイプセレクタ

部品タイプ名で特定の部品の全インスタンスにマッチします。部品定義名に一致する PascalCase を使用します。

```astyle
Resistor {
    stroke_color: #0000ff;
    fill_color: #cce0ff;
}

NPN {
    stroke_color: #006600;
}
```

### ID セレクタ

`#` プレフィックス付きの名前で特定の部品インスタンスにマッチします。カスケードで最も高い優先度を持ちます。

```astyle
#R1 {
    stroke_color: #ff0000;
    opacity: 0.6;
}

#Q1 {
    fill_color: #ffe0e0;
}
```

### 擬似要素セレクタ

部品ではない回路図レベルのビジュアル要素を対象とします。`::` プレフィックスなしの素のキーワードです：

| 擬似要素 | 説明 |
|---------|------|
| `background` | 回路図キャンバスの背景 |
| `grid` | グリッド線 |
| `wire` | ワイヤ接続（`->` / `--`）|
| `bus` | バス接続 |
| `bundle` | バンドル展開後のワイヤ（`==`）|
| `flow` | フローチャートのエッジ（`flow { A -> B }`）|
| `text` | 一般テキストラベル |
| `net_label` | ネットラベルテキスト |
| `pin` | ピンスタブとピンテキスト |
| `error` | DRC エラーマーカー |
| `note` | 自由配置のテキスト注釈（`notes { N1: note "..." }`）。エンジン側の `font_size` / `font_color` デフォルトと note 個別の inline `style { ... }` の中間にカスケード。 |
| `plot` | データプロット枠（`plots { P1: plot { ... } }`）。プロットのクローム — 背景・軸線・グリッド・テキストを制御。各プロットの inline `style { ... }` がこのルールより優先。 |
| `figure` | 装飾シェイプ（`figures { R: figure_rect ... }`）。共通デフォルト — ストローク色・線幅・塗り・角丸半径 — を設定し、各 figure の inline `style { ... }` で上書き可能。 |

## カスケード順序

複数のルールが同じ要素を対象とする場合、カスケード順序がどのプロパティが適用されるかを決定します。優先度が高いものが優先されます：

1. **インスタ��スのインラインスタイル**（`style { ... }`）-- 最高優先度
2. **モジュールスタイル**（`module { style { ... } }`）-- 高優先度（同じ���レクタで外部 `.astyle` より優先）
3. **外部 `.astyle` ファイル** -- 標準���先度
4. **擬似要素デフォルト** -- 最低優先度（ビルトインテーマのデフォルト）

各レベル内では、セレクタの詳細度で優先順位が決まります：ID セレクタ > タイプセレクタ > ユニバーサルセレクタ。
同じ詳細度のルールが2つある場合、後に記述されたルールが優先されます。

## インラインスタイル

インスタンス定義に `style { ... }` ブロックを直接記述することで、外部 `.astyle` ファイルを使わずにスタイルを適用できます。インラインスタイルはカスケードで最高優先度を持ち、ID セレクタよりも優先されます。

### 構文

```
R1: Resistor(value: 10k) style {
    stroke_color: #ff0000;
    stroke_width: 0.3mm;
}
```

`style { ... }` ブロックはインスタンスの配置ヒント（`place:`、`rot:`、`mirror:`）と同様に、インスタンスレベルのプロパティとして記述します。他のヒントと組み合わせて使用できます：

```
R1: Resistor(value: 10k) rot: 90 place: (5, 3) style {
    stroke_color: #ff0000;
    opacity: 0.6;
}
```

### プロパティ構文

インラインスタイルのプロパティ構文は `.astyle` ファイルと同じです。各プロパティはセミコロンで終了します：

```
style {
    property_name: value;
}
```

使用可能なプロパティと値の型は「部品プロパティ」セクションを参照してください。

### ユースケース

インラインスタイルは特に以下のケースで有用です：

- **Markdown 埋め込み**: ` ```aelm ` コードブロック内では外部 `.astyle` ファイルを参照できないため、インラインスタイルが唯一のスタイル指定方法です
- **単一コンポーネントの強調**: 特定のインスタンスだけを異なる色で表示する場合
- **プロトタイピング**: 外部ファイルを作成せずにスタイルを素早く試す場合

### `.astyle` との使い分け

| 用途 | 推奨方法 |
|------|---------|
| プロジェクト全体のテーマ | `.astyle` ファイル |
| 特定インスタンスの強調 | インラインスタイル or `.astyle` ID セレクタ |
| Markdown 埋め込み | インラインスタイル（唯一の方法） |

## プロパティ

### 部品プロパティ

これらのプロパティは部品セレクタ（`*`、タイプ、ID）に適用されます：

| プロパティ | 型 | 説明 |
|-----------|-----|------|
| `stroke_color` | 色 | 部品シンボルのアウトライン/線の色 |
| `stroke_width` | 長さ | 部品シンボルの線幅 |
| `fill_color` | 色 | 部品ボディの塗りつぶし色 |
| `opacity` | 浮動小数点 | 全体の不透明度（0.0 = 透明、1.0 = 不透明） |
| `font_size` | 長さ | 部品ラベルのテキストサイズ |
| `font_color` | 色 | 部品ラベルのテキスト色 |
| `visible` | 真偽値 | 部品の表示/非表示 |
| `rotation` | 整数 | 回転角度（0, 90, 180, 270） |
| `pin_labels` | 真偽値 | シンボル側の `show_label` デフォルトを上書き（#146）。`false` でマッチした部品の全ピン名ラベルを非表示、`true` でシンボルが `show_label: false` でも表示に戻す |
| `pin_numbers` | 真偽値 | シンボル側の `show_pin_number` デフォルトを上書き（#146）。`true` でパッド番号（`@N`）を表示 |

> **非推奨（#133）**: `#Id` セレクタで `position:` / `lock_level:` プロパティを使用してリバースシンクを行う機能は非推奨となりました。それぞれ `.aelm` 側のインラインヒント `place:` / `lock:` に置き換えられています。`.astyle` に記述した場合は警告 W051 / W052 が表示され、レイアウトには反映されません。

### ピン可視性カスケード（#146）

カスタムシンボルは**定義時**にピンごとの表示（`show_label:` / `show_pin_number:`）を決めますが、ライブラリを fork せずに**呼び出し側**で上書きしたい場合は `.astyle` とインスタンスレベルの `style { ... }` ブロックで `pin_labels` / `pin_numbers` を任意のセレクタに指定できます：

```astyle
/* すべての Resistor インスタンスのピン名を非表示 */
.Resistor { pin_labels: false; }

/* ただし R1 だけは表示し、パッド番号も出す */
#R1 { pin_labels: true; pin_numbers: true; }
```

単一インスタンスへのインライン指定:

```aelm
module Board {
    instances {
        R1: VendorResistorPart style { pin_labels: false; }
        R2: VendorResistorPart
    }
}
```

優先順位（高 → 低）:

1. インスタンス上の `style { ... }` ブロック
2. `.astyle` の `#Id` セレクタ
3. 型 / クラス セレクタ (`Resistor`, `.Resistor`)
4. ユニバーサル `*` セレクタ
5. シンボル定義側の `show_label` / `show_pin_number`（ベースライン）

### 擬似要素プロパティ

各擬似要素は特定のプロパティのサブセットをサポートします：

| プロパティ | 型 | 適用対象 | 説明 |
|-----------|-----|---------|------|
| `color` | 色 | `background`, `grid`, `wire`, `bus`, `plot` | 一般的な色 |
| `sub_color` | 色 | `grid`, `plot` | グリッド分割線の色 |
| `width` | 長さ | `wire`, `bus`, `plot` | 線幅 |
| `visible` | 真偽値 | `grid`, `wire`, `bus`, `pin`, `text`, `net_label` | 表示/非表示の切り替え |
| `fill_color` | 色 | `plot` | プロット描画域の背景色 |
| `font_size` | 長さ | `text`, `net_label`, `pin`, `note`, `plot` | テキストサイズ |
| `font_color` | 色 | `text`, `net_label`, `pin`, `note`, `plot` | テキスト色 |
| `background_color` | 色 | `background` | `background` における `color` のエイリアス |
| `text_color` | 色 | `text` | `text` における `font_color` のエイリアス |
| `stroke_color` | 色 | `figure` | 全 figure のデフォルトアウトライン色 |
| `stroke_width` | 長さ | `figure` | 全 figure のデフォルト線幅 |
| `fill` | 色 | `figure` | 全 figure のデフォルト塗り色 |
| `border_radius` | 長さ | `figure` | `figure_rect` の角丸半径（mm）。`0` または未指定 = シャープコーナー。 |

#### note 専用 inline スタイル

`notes { ... }` ブロック内の各 note には、stylesheet の `note { ... }` よりも優先されるリッチな `style { ... }` ブロックを書けます：

| プロパティ | 値 | 説明 |
|-----------|-----|------|
| `font_size` | 数値 (mm) | 文字サイズ |
| `fill` | 色 | 文字色（stylesheet 側の `font_color` に対応する inline 専用キー） |
| `font_weight` | `bold` / `normal` | 太字 / 通常 |
| `font_style` | `italic` / `normal` | 斜体 / 通常 |
| `background` | `none` / `transparent` / `#rrggbb` | メモカード背景。`none` でカードを描かず、本文だけ浮かせる。 |
| `text_align` | `left` / `center` / `right` | カード内での行ごとの水平揃え。デフォルトは `center`。`place:` を中心としたカード位置自体は変わらない。 |

例:

```aelm
notes {
    N1: note "warning"
        place: (0, 0)
        style { font_weight: bold; fill: "#cc0000"; background: "none"; }

    N2: note [
        左寄せの
        本文
    ]
        place: (5, 0)
        style { text_align: left; }
}
```

#### figure 専用 inline スタイル

`figures { ... }` 内の各シェイプには、`.astyle` の `figure { ... }` ルールより優先されるシェイプごとの `style { ... }` ブロックを書けます：

| プロパティ | 型 | 説明 |
|-----------|-----|------|
| `stroke_color` | 色 | アウトライン色 |
| `stroke_width` | 長さ (mm) | アウトライン幅 |
| `fill` | 色 | 塗り色（`none` または `transparent` = 塗りなし） |
| `border_radius` | 数値 (mm) | `figure_rect` の角丸半径。`0` または未指定 = シャープコーナー。 |
| `stroke_dash` | 文字列 | 破線パターン（例: `"4 2"` — ダッシュ長・ギャップ長を mm で） |
| `stroke_cap` | `"butt"` / `"round"` / `"square"` | 線端スタイル |
| `stroke_join` | `"miter"` / `"round"` / `"bevel"` | 折れ線の接合スタイル |

例 — `.astyle` の cascade デフォルトを利用した角丸ラベルボックス:

```astyle
/* my-board.astyle */
figure {
    stroke_color: #004488;
    border_radius: 1.5mm;
}
```

```aelm
figures {
    /* stylesheet から stroke_color と border_radius を継承 */
    FRAME: figure_rect place: (0, 0) size: (20, 10)
        style { fill: "#e8f0ff"; }

    /* シート側の border_radius を狭い値で上書き */
    BADGE: figure_rect place: (22, 0) size: (6, 4)
        style { stroke_color: "#cc6600"; fill: "#fff3e0"; border_radius: 2.0; }
}
```

## 値の型

### 色

16進数の色値（オプションのアルファチャンネル付き）：

| 形式 | 例 | 説明 |
|------|-----|------|
| `#RRGGBB` | `#ff0000` | 不透明色（赤） |
| `#RRGGBBAA` | `#00000000` | アルファ付き色（完全透明の黒） |

### 長さ

長さはミリメートルで指定します：

```astyle
stroke_width: 0.3mm;
font_size: 2.5mm;
width: 0.5mm;
```

### その他の型

| 型 | 例 | 説明 |
|-----|-----|------|
| 浮動小数点 | `0.6`, `1.0` | 小数値。`opacity` に使用 |
| 整数 | `90`, `270` | 整数値。`rotation` に使用 |
| 真偽値 | `true`, `false` | トグルフラグ |
| タプル | `(3, 5)` | グリッド単位の座標ペア |
| キーワード | `Auto`, `Wire` | 列挙値 |

## @import

スタイルシートは `@import` で他の `.astyle` ファイルをインポートできます：

```astyle
@import "path/to/base-style.astyle";

// 特定のルールをオーバーライド
#R1 {
    stroke_color: #ff0000;
}
```

インポートされたルールは、インポート元ファイルで定義されたルールより低い優先度を持ちます。インポートパスはインポート元ファイルのディレクトリからの相対パスです。

## 完全な例

すべてのセレクタ種別と一般的なプロパティを示す `.astyle` ファイルの完全な例：

```astyle
// Background
background {
    color: #fffacd;
}

// Grid
grid {
    color: #4169e1;
    sub_color: #b0c4de;
    visible: true;
}

// Universal
* {
    stroke_color: #333333;
    stroke_width: 0.3mm;
    fill_color: #00000000;
    opacity: 1.0;
}

// Text
text {
    font_size: 2.5mm;
    font_color: #ff00ff;
}

// Wire
wire {
    color: #ff0000;
    width: 0.5mm;
}

// Type selector
Resistor {
    stroke_color: #0000ff;
    stroke_width: 0.4mm;
    fill_color: #cce0ff;
}

// ID selector (highest priority)
#R1 {
    stroke_color: #ff0000;
    opacity: 0.6;
}
```

## 擬似要素リファレンス

各擬似要素と適用可能なプロパティの詳細リファレンスです。

### `background`

回路図キャンバスの背景を制御します。

| プロパティ | 型 | デフォルト | 説明 |
|-----------|-----|-----------|------|
| `color` | 色 | `#ffffff` | 背景色 |
| `background_color` | 色 | `#ffffff` | `color` のエイリアス |

### `grid`

グリッド線の描画を制御します。

| プロパティ | 型 | デフォルト | 説明 |
|-----------|-----|-----------|------|
| `color` | 色 | `#cccccc` | 主グリッド線の色 |
| `sub_color` | 色 | `#eeeeee` | サブグリッド線の色 |
| `visible` | 真偽値 | `true` | グリッドの表示/非表示 |

### `wire`

ワイヤ接続の描画を制御します。

| プロパティ | 型 | デフォルト | 説明 |
|-----------|-----|-----------|------|
| `color` | 色 | `#000000` | ワイヤの色 |
| `width` | 長さ | `0.3mm` | ワイヤの線幅 |
| `visible` | 真偽値 | `true` | ワイヤの表示/非表示 |

### `bus`

バス接続の描画を制御します。

| プロパティ | 型 | デフォルト | 説明 |
|-----------|-----|-----------|------|
| `color` | 色 | `#0000ff` | バスの色 |
| `width` | 長さ | `0.6mm` | バスの線幅 |
| `visible` | 真偽値 | `true` | バスの表示/非表示 |

### `bundle`

`==` 演算子で展開されたバンドルワイヤ（`MCU.i2c == SENSOR.i2c` が個別信号に平坦化されたもの）の描画を制御します。`bundle` の指定は、組み込みのバンドル色・バンドル側 `style { line_width: ... }` の両方を上書きするため、`.astyle` 側が常に優先されます。

| プロパティ | 型 | デフォルト | 説明 |
|-----------|-----|-----------|------|
| `color` | 色 | `#003c78` | バンドル線・マーカー色 |
| `width` | 長さ | `0.4mm` | バンドル線の幅 |

```astyle
bundle {
    color: #00a0ff;
    width: 0.5mm;
}
```

### `flow`

`flow { A -> B ->{yes} C }` で描画されるフローチャートのエッジ（三次ベジェ + 矢印ヘッド + ラベル）の描画を制御します。

| プロパティ | 型 | デフォルト | 説明 |
|-----------|-----|-----------|------|
| `color` | 色 | `#000000` | 曲線・矢印・ラベル色 |
| `width` | 長さ | `0.35mm` | ベジェ線幅 |

```astyle
flow {
    color: #d13f3f;
    width: 0.5mm;
}
```

### `text`

一般テキストラベルの描画を制御します。

| プロパティ | 型 | デフォルト | 説明 |
|-----------|-----|-----------|------|
| `font_size` | 長さ | `2.0mm` | テキストサイズ |
| `font_color` | 色 | `#000000` | テキスト色 |
| `text_color` | 色 | `#000000` | `font_color` のエイリアス |
| `visible` | 真偽値 | `true` | テキストの表示/非表示 |

### `net_label`

ネットラベルテキストの描画を制御します。

| プロパティ | 型 | デフォルト | 説明 |
|-----------|-----|-----------|------|
| `font_size` | 長さ | `1.8mm` | ラベルテキストサイズ |
| `font_color` | 色 | `#006600` | ラベルテキスト色 |
| `visible` | 真偽値 | `true` | ネットラベルの表示/非表示 |

### `pin`

ピンスタブとピンテキストの描画を制御します。

| プロパティ | 型 | デフォルト | 説明 |
|-----------|-----|-----------|------|
| `font_size` | 長さ | `1.5mm` | ピン名テキストサイズ |
| `font_color` | 色 | `#666666` | ピン名テキスト色 |
| `visible` | 真偽値 | `true` | ピン名の表示/非表示 |

### `error`

DRC エラーマーカーの描画を制御します。

| プロパティ | 型 | デフォルト | 説明 |
|-----------|-----|-----------|------|
| `color` | 色 | `#ff0000` | エラーマーカーの色 |
| `font_size` | 長さ | `1.5mm` | エラーメッセージのテキストサイズ |
| `font_color` | 色 | `#ff0000` | エラーメッセージのテキスト色 |

### `note`

`notes { ... }` ブロック内のテキスト注釈のデフォルト外観を制御します。3 段カスケード: エンジンデフォルト → この `note { ... }` 擬似要素 → note ごとの inline `style { ... }`。

| プロパティ | 型 | デフォルト | 説明 |
|-----------|-----|-----------|------|
| `font_size` | 長さ | `2.0mm` | 注釈テキストサイズ |
| `font_color` | 色 | `#000000` | 注釈テキスト色 |

```astyle
note {
    font_size: 2.2mm;
    font_color: #333333;
}
```

### `plot`

データプロット枠（`plots { P1: plot { ... } }`）のクロームを制御します。3 段カスケード: エンジンデフォルト → この `plot { ... }` 擬似要素 → プロットごとの inline `style { ... }`。詳細は [DSL Plot — 外部 `.astyle` カスケード](ja-DSL-Plot#外部-astyle-カスケード) を参照。

| プロパティ | 型 | デフォルト | 説明 |
|-----------|-----|-----------|------|
| `fill_color` | 色 | `#ffffff` | プロット描画域の背景色（inline の `background` に対応） |
| `color` | 色 | `#000000` | 軸線・外枠色（inline の `border_color` に対応） |
| `width` | 長さ | `0.25mm` | 外枠線幅（inline の `border_width` に対応） |
| `sub_color` | 色 | `#cccccc` | グリッド線色（inline の `grid_color` に対応） |
| `font_size` | 長さ | `1.8mm` | 目盛・軸ラベルのサイズ |
| `font_color` | 色 | `#000000` | 目盛・軸・凡例テキスト色（inline の `text_color` に対応） |

```astyle
plot {
    fill_color: #f0f8ff;
    color: #003366;
    sub_color: #aaccdd;
    font_size: 2.0mm;
}
```

### `figure`

`figures { ... }` ブロック内の全装飾シェイプのデフォルト外観を制御します。3 段カスケード: エンジンデフォルト → この `figure { ... }` 擬似要素 → figure ごとの inline `style { ... }`。

| プロパティ | 型 | デフォルト | 説明 |
|-----------|-----|-----------|------|
| `stroke_color` | 色 | `#888888` | 全 figure のアウトライン色 |
| `stroke_width` | 長さ | `0.25mm` | 全 figure のアウトライン幅 |
| `fill` | 色 | `none` | 全 figure の塗り色 |
| `border_radius` | 長さ | `0` | `figure_rect` の角丸半径（mm）。`0` = シャープコーナー。 |

```astyle
figure {
    stroke_color: #004488;
    stroke_width: 0.3mm;
    border_radius: 1.5mm;
}
```

各 figure の inline `style { ... }` は常にこのルールより優先されます。inline で指定されていないプロパティはこの擬似要素、さらにエンジンデフォルトへとフォールスルーします。
