# DSL プロット（データ波形・関数トレース）

> :book: [English version here](en-DSL-Plot)

Aelm は `plots {}` ブロックで回路図上に直接データプロットを描画します。プロットは純粋な装飾要素で、DRC やルーティングは無視します。`notes {}` / `figures {}` と並ぶ第 4 のアノテーション要素で、`0.4.0` から利用可能です。

## クイック例

```
plots {
    P1: plot {
        place: (50, 0)
        size: (60, 25)
        x: { range: 0..0.005, label: "t [ms]", scale: 1000, grid: true }
        y: { range: -1..1, label: "V" }
        traces {
            sin_wave: y = sin(2*pi*1000*x) label: "Vin"
            shifted:  y = 0.5*sin(2*pi*1000*x + 0.785) label: "Vout"
        }
    }
}
```

`examples/plot-showcase.aelm` と `examples/csv-plot.aelm` がすべての機能を実演します。

## 3 種類のトレースソース

1 つのプロットで以下を任意に組み合わせられます:

1. **関数トレース** — `y = <式>` を `x.range` 範囲で評価。
2. **CSV ソース** — `source: "data/file.csv"` と `x.col` / `y.col` で列指定。
3. **インラインサンプル** — `samples: [(x0, y0), (x1, y1), ...]` で点列を直書き。

### 関数トレース

```
traces {
    impulse: y = exp(-x) * sin(2*pi*5*x) label: "step response"
}
```

組み込み関数: `sin` / `cos` / `tan` / `asin` / `acos` / `atan` / `exp` / `log`（10 進）/ `ln` / `sqrt` / `abs`。組み込み定数: `pi` / `e` および Unicode の `π`。演算子: `+ - * / ^` と括弧グループ。

式は IR 構築時に 1 度だけ解析され、X 範囲を 512 等分してサンプリングされます。式が不正な場合は `E_PLOT_004` を該当トレースのスパンで発出します。

### CSV ソース

```
P_SCOPE: plot {
    place: (10, 0)
    size: (60, 25)
    source: "data/scope-capture.csv"
    x: { col: "time", range: 0..0.005, label: "t [s]" }
    y: { col: "voltage", label: "V" }
    decimation: { max_points: 2000 }
}
```

パスは `.aelm` ファイルからの相対パスで解決されます。CSV はヘッダ行必須、列は文字列名（`col: "time"`）または 0 始まりの整数（`col: 0`）で指定できます。

ファイル本体の読み込みはホスト（CLI / WASM ブリッジ）が責任を持ちます。Aelm CLI はディスクから自動で読み込みます。VSCode 拡張では既存の `parse_with_imports` パイプライン経由でファイルマップが渡されます。ファイル不在時はトレースを空で描画し（エラーにならない）、データ欠落で回路図全体が壊れることはありません。

### インラインサンプル

2 つの構文形式が使えます。同一ブロック内で混在も可能です:

**括弧形式**（従来）:
```
samples: [(0, 0), (1, 0.3), (2, 0.7), (3, 0.95), (4, 1.0)]
```

**raw（bare）形式** — CSV スタイルの改行区切り `x, y`:
```
samples: [
    0, 0
    1, 0.3
    2, 0.7
    3, 0.95
    4, 1.0
]
```

どちらの形式でも同一の IR を生成します。bare 形式はスプレッドシートやオシロスコープのキャプチャデータを括弧で囲まずにそのまま貼り付けるのに便利です。2 つの形式は同じ `samples:` ブロック内で自由に混在できます:

```
samples: [
    (0, 0)
    1, 0.3
    (2, 0.7)
    3, 0.95
    4, 1.0
]
```

`.aelm` ソースに直接含めたい小さなデータ用。CSV ファイルやデコーダ依存なしで使えます。

## `x.range` は必須

関数トレース・サンプルトレースを持つプロットでは `x.range` が **必須** です。省略すると IR 構築時に `E_PLOT_RANGE` が発出されます。CSV のみのプロットでは `x.range` を省略してデータの実数値範囲に自動フィットさせられますが、明示することを推奨します。

`y.range` は任意で、省略時はトレースデータに自動フィットします。明示するとエディット間で軸が安定します。

## 間引き（LTTB）

`max_points` のデフォルトは 2000 で、それを超えるデータセットは LTTB（Largest-Triangle-Three-Buckets）アルゴリズムで間引かれます。両端は常に保持され、視覚的に重要な点が選ばれるため、10 万行の CSV キャプチャでもポリラインの形状が忠実に保たれます。

```
decimation: { max_points: 1000 }
```

## デュアル Y 軸

```
P3: plot {
    place: (15, 30)
    size: (60, 25)
    x:  { range: 0..0.001, label: "t [s]" }
    y:  { range: -5..5,  label: "V" }
    y2: { range: 0..100, label: "I [mA]" }
    traces {
        voltage: y = 5*sin(2*pi*1000*x) label: "V"
        current: y = 50 + 30*cos(2*pi*1000*x) label: "I" y2: true
    }
}
```

`y2: true` で右側の第 2 軸にバインドします。右余白が広がって y2 軸の目盛ラベル分のスペースを確保します。

## 軸スケール

```
x: { range: 0..0.005, label: "t [ms]", scale: 1000 }
```

`scale` は **目盛ラベル表示専用** の倍率です。データが秒単位でも `scale: 1000` でミリ秒表示にできます。トレースデータや内部座標は常に元の値で扱われ、レンダリングされる目盛文字列だけが掛け算されます。

## グリッド線

```
x: { range: 0..1, grid: true }
y: { range: -1..1, grid: true }
```

各軸ごとに `grid: true` で目盛位置に薄灰色の点線を引きます。

## 対数軸

任意の軸（x / y / y2）に `log: true` を追加すると、サンプリング・座標
変換・目盛り生成のすべてが log10 スケールに切り替わります。Bode 線図、
インピーダンスプロット、熱応答、ダイナミックレンジなど、複数桁にわたる
データを扱う分野で有用です。

```
x: { range: 1 .. 100000, label: "f [Hz]", log: true, grid: true }
y: { range: -40 .. 5,    label: "|H(f)| [dB]",      grid: true }
```

`range:` の両端は正値である必要があります（`log10(0)`, `log10(< 0)` は
未定義）。対数軸上の非正値データ点は枠端にクリップせず描画から除外され
ます。目盛りは可視範囲内の各 10 進位（1, 10, 100, 1k, 10k…）に打たれ、
範囲が 1〜2 桁しかない場合は中間の 2×・5× 位にも追加されます。

## calc 駆動トレース

同一モジュール内に `calcs {}` ブロックがある場合、トレース式は calc の
変数や計算式の結果を名前で参照できます。WebView で変数値を編集すると、
パースやレイアウトを再実行せずに関連プロットが再描画されます。

```
calcs {
    R: var 10k type: Ohm
    C: var 100n type: Farad
    fc: formula "1 / (2 * pi * R * C)"
}

plots {
    BODE_MAG: plot {
        place: (0, 8)
        size: (30, 15)
        x: { range: 1 .. 100000, label: "f [Hz]", log: true, grid: true }
        y: { range: -40 .. 5,    label: "Gain [dB]",       grid: true }
        traces {
            mag: y = 20*log(1 / sqrt(1 + (x/fc)^2)) label: "|H(f)|"
        }
    }
}
```

トレース識別子 `fc` は計算式の評価結果、`R`/`C` は基底 SI 数値
（`10000.0`、`1.0e-7`）に解決されます。スイープ変数 `x` は同名の calc
識別子があった場合も常に優先されます。

## トレースのインラインスタイル

```
traces {
    raw: y = sin(x) style {
        stroke_color: #cc0000;
        stroke_width: 0.4;
        dash: "4 2";
    }
}
```

`stroke_color` / `stroke_width` / `dash`（mm 単位の空白区切り）でトレースごとに 6 色パレットを上書きできます。

## プロットフレームのインラインスタイル

```
P1: plot {
    place: (...)
    size: (60, 25)
    x: { ... }
    y: { ... }
    traces { ... }
    style {
        background: #fafafa;
        border_color: #444444;
        border_width: 0.3;
        grid_color: #cccccc;
        text_color: #222222;
        font_size: 2.0;
    }
}
```

すべてのスタイルプロパティは任意です。それぞれプロット枠のクロームの 1 要素を上書きします:

| プロパティ | 型 | デフォルト | 説明 |
|-----------|-----|-----------|------|
| `background` | 色 | `#ffffff` | プロット描画域の背景色 |
| `border_color` | 色 | `#000000` | 外枠・軸線の色 |
| `border_width` | 数値 (mm) | `0.25` | 外枠・軸線の線幅 |
| `grid_color` | 色 | `#cccccc` | グリッド線の色（`axis.grid: true` 時） |
| `font_size` | 数値 (mm) | `1.8` | 目盛ラベル・軸ラベルのフォントサイズ |
| `text_color` | 色 | `#000000` | 目盛ラベル・軸ラベル・凡例テキストの色 |

## 外部 `.astyle` カスケード

プロットは `plot` 擬似要素セレクタを通じて標準の `.astyle` スタイルシートに参加します。カスケード順序（低→高優先度）:

1. **エンジンデフォルト** — 白背景、黒枠、薄灰グリッド
2. **外部 `plot { ... }`（`.astyle` 内）** — プロジェクト全体またはファイル単位のテーマ
3. **インライン `style { ... }`（plot 上）** — 個別プロットの上書き

`.astyle` ファイルは**同名隣接ルール**で解決されます: `foo.aelm` は同ディレクトリの `foo.astyle` を自動で読み込みます。`.aproj` への記述は不要です。

```astyle
// plot-showcase.astyle — plot-showcase.aelm 内の全プロットに適用
plot {
    fill_color: #f0f8ff;
    color: #003366;
    sub_color: #aaccdd;
}
```

`plot` 擬似要素は標準のスタイルシートプロパティを受け付け、プロット枠のプロパティにマッピングされます:

| `.astyle` プロパティ | マッピング先 | 説明 |
|---------------------|-------------|------|
| `fill_color` | `background` | プロット描画域の背景色 |
| `color` | `border_color` | 軸線・外枠色 |
| `width` | `border_width` | 外枠線幅 |
| `sub_color` | `grid_color` | グリッド線色 |
| `font_size` | `font_size` | 目盛・軸ラベルサイズ |
| `font_color` | `text_color` | 目盛・軸・凡例テキスト色 |

インライン `style { ... }` がある場合、そのプロットに限りインライン値が `.astyle` を上書きします。同ファイル内の他のプロットは `.astyle` の値を引き続き受け取ります。

関連: [スタイルリファレンス — `plot`](ja-Style-Reference#plot)。

## インタラクティブ操作

プロットは VSCode キャンバス上でパーツや note と同様のジェスチャの一部をサポートします:

| ジェスチャ | 対応 | キー / メニュー |
|------------|------|----------------|
| ドラッグで配置変更 | あり | マウスドラッグ → `place:` 書き換え |
| ロック | あり | 右クリック → Lock Level → `lock:` 書き込み |
| 回転 | なし | プロット枠は軸固定。回転すると目盛ラベルが読めなくなるため |
| ミラー | なし | 回転と同じ理由 |
| 削除 | なし | エディタ側でプロットブロックを削除 |
| コード ↔ キャンバスハイライト | あり | クリック / カーソル連動 |

### ドラッグで配置変更

プロットを左クリックしてドラッグすると位置を変更できます。リリース時に `.aelm` ソースの `place:` がスナップされたグリッド位置に書き換えられます。Ctrl+Z で元に戻せます。

### ロック

プロットを右クリック → **Lock Level** → レベルを選択（Layout Locked / Group Locked 等）。`lock:` ヒントがプロット本体内に挿入または更新されます:

```
P1: plot {
    place: (15, -25)
    lock: layout_locked
    size: (60, 25)
    ...
}
```

ロック中のプロットはドラッグを拒否し、ロック警告がフラッシュします。右クリック → Lock Level → Unlocked で `lock:` 行が削除されます。

WASM API: `apply_plot_move(source, plot_id, dx, dy)` / `apply_plot_lock(source, plot_id, level)`。

## 配置

`place:` は `figures {}` と同じ形式を受け付けます:

- 絶対グリッド座標: `place: (50, 0)`
- ピン相対: `place: U1.out(2, 4)` — 既知のインスタンスのピンに固定

未知のインスタンスを参照すると `E_PLOT_003` を発出します。

`size:` はグリッドセル単位（既定で 1 セル = 2.54 mm）。`figures { figure_rect ... size: ... }` と同じです。

## 診断コード

| コード | 条件 |
|------|------|
| `E_PLOT_001` | 同じ `plots {}` 内で id が重複 |
| `E_PLOT_RANGE` | 関数/サンプルトレースを持つのに `x.range` 不在 |
| `E_PLOT_003` | ピン相対 `place:` が未知のインスタンスを参照 |
| `E_PLOT_004` | トレース式の構文解析失敗 |

## できないこと

- 電気的接続には影響しません（DRC は無視）。
- 自動配置はしません — `place:` と `size:` を手で指定します（Aelm のアノテーション層の方針と同じ）。
- 対数軸、散布図のみ、ヒストグラムなどはサポート外。
- 式評価器は意図的にシンプル — ユーザー定義関数、複数変数、微分などはなし。複雑な処理はホスト側で済ませて CSV で投入してください。

## 関連

- [DSL Notes](ja-DSL-Notes) — Phase 1 アノテーション層。
- [DSL Figure](ja-DSL-Figure) — 兄弟の装飾ブロック（線・図形・パラメトリック曲線・ミラー）。
- [DSL Math](ja-DSL-Math) — note 内 LaTeX 数式（Phase 3）。
- [Feature Versions](ja-Feature-Versions) — 機能ごとの追加バージョン。
