# DSL Figure

> :book: [English version](en-DSL-Figure)

`figures` は回路図に添える純粋な装飾図形ブロックで、電気的な振る舞いには一切影響しません。DRC とルーティングは無視します。グループ化用の枠線、注釈用の矢印、整列ガイド、信号波形のスケッチ、装飾的なジオメトリなどに使います。このページでは 13 種のプリミティブ、配置ヒント、Figure ごとの style ブロック、キャンバス上の操作、`parametric` / `pattern` / `mirror` の高度な種類を解説します。

## ブロックの書き方

各 Figure は `id`、必要パラメータ付きのプリミティブキーワード、任意のヒント群からなります。

```
figures {
    BG: figure_rect place: (0, 0) size: (20, 12)
        style { stroke_color: "#0066cc"; fill_color: "#e8f0ff"; }

    GUIDE: line from: (0, 0) to: (10, 5)
        style { stroke_dash: "2 1"; }
}
```

`figures { }` ブロックは `module { }` の中だけに置けます。`.aelm` ファイルのトップレベルには置けません。

## プリミティブ

### 閉じた図形

| キーワード | パラメータ | 補足 |
|---|---|---|
| `figure_rect` | `place:` `(x, y)`, `size:` `(w, h)` | 軸並行の矩形。インラインスタイル `style { border_radius: 1.5mm; }` で角を丸められます。 |
| `circle` | `place:` `(cx, cy)`, `radius:` `r` | `place:` を中心とする円。 |
| `ellipse` | `place:` `(cx, cy)`, `radius:` `(rx, ry)` | X/Y 半径を別に指定する楕円。 |
| `triangle` | `place:` `(x, y)`, `size:` `(w, h)` | 底辺左端を起点とする上向き二等辺三角形。頂点は `place + (w/2, h)`。 |
| `polygon` | `place:` `(x, y)`, `points:` `[(dx, dy), ...]` | 閉じたポリゴン。点は `place:` からのグリッドセル単位のオフセット。 |

### 開いた図形

| キーワード | パラメータ | 補足 |
|---|---|---|
| `line` | `from:` `(x, y)`, `to:` `(x, y)` | 2 点間の直線。 |
| `polyline` | `from:` `(x, y)`, `points:` `[(dx, dy), ...]` | 開いた折れ線。点は `from:` からのオフセット。 |
| `arc` | `center:` `(cx, cy)`, `radius:` `r`, `from_deg:` `θ₀`, `sweep_deg:` `Δθ` | 円弧。`sweep_deg` が負の場合は逆向き。 |
| `arrow` | `from:` `(x, y)`, `to:` `(x, y)` | `to:` に小さな塗りつぶし矢じりが付いた線。 |

### テキスト

| キーワード | パラメータ | 補足 |
|---|---|---|
| `figure_text` | `"text"`, `place:` `(x, y)` | `place:` に描画されるテキストラベル。フォント / 色はスタイルカスケードから取得。 |

<a id="parametric"></a>
### パラメトリック曲線

`parametric` は 2 つの式（`t` の関数）でサンプリングして描く曲線です。ポリラインまたはドット雲として描画されます。

```
SIN: parametric x: "t" y: "3 * sin(t)" t: (0, 6.28, 0.05) connect: line
    style { stroke_color: "#006600"; }
    place: (0, 0)
```

| パラメータ | 意味 |
|---|---|
| `x:` `"expr"` | X 座標の式（グリッド単位）。 |
| `y:` `"expr"` | Y 座標の式（グリッド単位）。 |
| `t:` `(start, end, step)` | サンプル範囲とステップ幅。`t` は `start` から `end` まで `step` ずつ進む。 |
| `connect:` | `line`（ポリライン、デフォルト）または `none`（ドット雲、サンプルごとに小さな円）。 |

式言語が理解する要素:

- 自由変数 `t`。
- 数値リテラルと四則演算子 `+ - * /`。
- `pow(a, b)`, `sqrt(x)`, `abs(x)`, `exp(x)`, `log(x)`。
- `sin(x)`, `cos(x)`, `tan(x)`, `atan(x)`, `atan2(y, x)`。
- `min(a, b)`, `max(a, b)`。

サンプル密度には上限があります。`step` が極端に小さく（例: 広範囲に対して `0.0001`）なる場合は `E_FIG_007` 診断を発し、誤って数百万サンプルを描こうとしてレンダラがロックするのを防ぎます。

<a id="pattern--mirror"></a>
### パターン（複製）

`pattern` はソース Figure を回転またはグリッド配置で複数の合成コピーとして展開します。ソースはそのまま残り、コピーは `#1`, `#2`, … と接尾辞付きの別アイテムとして現れ、パターン宣言側で上書きされない限りソースのスタイルを継承します。

回転パターン:

```
PETAL: polygon place: (5, 0) points: [(0, 0), (1, -2), (-1, -2)]
    style { fill_color: "#ffaa44"; }

FLOWER: pattern source: PETAL rotate_around: (0, 0) count: 8 step_deg: 45
```

グリッドパターン:

```
DOT: circle place: (0, 0) radius: 0.5

GRID: pattern source: DOT axis_replicate: (count_x: 5, count_y: 3, dx: 2, dy: 2)
```

| モード | 必須キー |
|---|---|
| `rotate_around: (cx, cy) count: N step_deg: Δθ` | `N` 個の回転コピーを生成。`i` 番目は `(cx, cy)` を中心に `i * Δθ` 回転。 |
| `axis_replicate: (count_x: nx, count_y: ny, dx: Δx, dy: Δy)` | `nx × ny` グリッド（原点を除く）を `(i * Δx, j * Δy)` グリッドセル平行移動して生成。 |

### ミラー（鏡映）

`mirror` はソース Figure を 1 枚の鏡映コピーとして軸または任意の線に対して反射します。展開されたコピーは id `<mirror_id>#1` を持ちます。パターンと同様、ソース自体は不変です。

```
WAVE: parametric x: "t" y: "3 * sin(t)" t: (0, 6.28, 0.05) connect: line
    style { stroke_color: "#006600"; }
    place: (0, 0)

MR_X: mirror source: WAVE axis: x
    style { stroke_color: "#cc0000"; }
```

| 軸の指定 | 意味 |
|---|---|
| `axis: x` | 左右反転 — X 座標を反転、鏡面は垂直な Y 軸。 |
| `axis: y` | 上下反転 — Y 座標を反転、鏡面は水平な X 軸。 |
| `axis_line: from (x₁, y₁) to (x₂, y₂)` | 2 点を通る任意の線に対する反射。 |

ソース Figure の `place:` オフセットはミラー展開に伝搬するので、ソースをドラッグするとミラーコピーも追従します。

## 配置ヒント

すべての Figure プリミティブで使えるヒント:

| ヒント | 効果 |
|---|---|
| `place: (x, y)` | 図形ジオメトリの後に適用される平行移動オフセット（グリッド単位、ハーフグリッド可）。 |
| `z: <int>` | 重ね順。小さいほど奥、大きいほど手前。デフォルト `0`。 |
| `rot: 0 / 90 / 180 / 270` | アンカー周りの回転（時計回り）。 |
| `lock: <level>` | Figure を固定 — `unlocked` / `group_locked` / `layout_locked` / `route_locked` / `full_locked`。 |
| `visible: true / false` | `false` でジオメトリを非表示にするが、キャンバス上にヒットターゲット用の小さなダイヤモンドマーカーは残ります。 |
| `interactive: true / false` | `false` で WebView のヒットテストから外す — クリックは背後のアイテムに通り抜けます。 |
| `style { ... }` | Figure ごとのインラインスタイル — [Style Reference](ja-Style-Reference#figure-inline-style-per-figure) を参照。 |

`parametric` / `pattern` / `mirror` には本体側のアンカーがないので、位置決めは `place:` のみで行います。

### ハーフグリッドスナップ

ドラッグ操作は `place:` を 0.5 ステップのフルグリッド単位（1.27 mm）で書き戻します。手書きソースでも同じ分数表記が使えます。

```
F: circle place: (4, 4) radius: 1
    place: (2.5, -0.5)
```

## キャンバス上の操作

WebView プレビューでの操作:

| ジェスチャー | 効果 |
|---|---|
| クリック | Figure を選択、ソース該当行を表示。 |
| ドラッグ（本体） | スナップ済みデルタで Figure を平行移動。本体キーワード（`from:` / `to:` / `place:` / `center:`）が一括で動き、`size:` / `radius:` は変更されない。 |
| ドラッグ（頂点） | `polygon` / `polyline` は各頂点に小さなハンドルが付き、`points: [...]` の単一 `(x, y)` ペアだけを書き換える。 |
| `R` キー | `rot:` を 90° 進める。 |
| `L` キー | `lock:` を `unlocked` ↔ `layout_locked` でトグル。 |
| `V` キー | `visible:` をトグル。 |
| `Del` キー | `<id>: ...` ブロック全体を削除。 |
| 右クリック | コンテキストメニュー（回転 / ロック / 表示 / インタラクティブ切替 / 削除）。 |

`pattern` / `mirror` の展開コピー（id に `#` を含むもの）も独自のインタラクティブアイテムを持ちます。ドラッグするとミラーやパターンメタデータの `place:` がシフトし、鏡映や回転が新しい位置に追従します。ミラーコピーにホバーすると、ミラー軸に沿った破線のガイドが表示されます。

## スタイル

詳細プロパティ一覧は [Style Reference — `figure` selector](ja-Style-Reference#figure-selector) を参照。カスケード順:

1. `.astyle` の `figure { ... }` デフォルト。
2. Figure ごとのインライン `style { ... }`。

ミラー / パターンの展開コピーは、メタデータ宣言で上書きされない限りソース Figure のスタイルを継承します。

```astyle
figure {
    stroke_color: #004488;
    stroke_width: 0.25mm;
    border_radius: 1.5mm;
}
```

## 診断

| コード | 発火条件 |
|---|---|
| `E_FIG_006` | パラメトリック式のパース失敗（`x:` / `y:` の構文エラー）。 |
| `E_FIG_007` | サンプル数が安全な上限を超えた — 範囲に対して `t_step` が小さすぎる。 |
| `E_FIG_008` | `pattern` / `mirror` が存在しないソース Figure を参照している。 |
| `E_FIG_009` | `pattern` / `mirror` が自分自身を参照している（循環）。 |

## 関連項目

- [DSL Notes](ja-DSL-Notes) — 兄弟のテキスト注釈ブロック。
- [DSL Plot](ja-DSL-Plot) — データプロット注釈ブロック。
- [Style Reference](ja-Style-Reference) — Figure 関連スタイルプロパティ。
- [Editor Interactive Core](ja-Editor-Interactive-Core) — ドラッグ / 回転 / ロックのジェスチャーマトリクス。
- [Feature Versions](ja-Feature-Versions) — 各 Figure 機能の導入バージョン。
