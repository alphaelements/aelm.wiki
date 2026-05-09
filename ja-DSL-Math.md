# DSL 数式（インライン LaTeX 風タイプセット）

> :book: [English version](en-DSL-Math)

Aelm はノート本文中の `$ ... $` を数式フェンスとして扱い、KaTeX 由来のメトリクスでレイアウトします。イタリック体の変数、立体の数字・演算子・ギリシャ文字、分数・平方根・大演算子・行列などを正しく組版します。

グリフは SIL OFL-1.1 の KaTeX フォントからビルド時に抽出されます。フォントファイル自体はバイナリには同梱されず、利用するグリフのアウトラインだけが含まれます。

## クイック例

```
notes {
    N_QUAD: note "二次方程式: $x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$"
        place: (0, 0)
        style { font_size: 3.5; }
}
```

`examples/math-showcase.aelm` に各カテゴリの実例があります。

## バックスラッシュは「1 個」

aelm の文字列リテラルはバックスラッシュエスケープを解釈しません。LaTeX コマンドは **1 個のバックスラッシュ** で書きます。

```
"$\frac{1}{2}$"   // ✓ 正しい — 分数として組版される
"$\\frac{1}{2}$"  // ✗ 誤り — 数式層は文字としてそのまま受け取る
```

JSON / TOML / 多くのプログラミング言語と逆なので、初見ではかならず引っかかります。

## テキストと数式の混在

ノートの 1 行内で平文と数式フェンスを自由に混ぜられます。

```
"和: $\sum_{i=1}^{n} i = \frac{n(n+1)}{2}$（n >= 1 のとき）"
```

平文部分は通常のノートフォント、`$ ... $` の中だけが数式タイプセッタを通ります。分子・上限・指数による上方向、分母・下限・添字による下方向の伸びは bbox / カードサイズに自動反映されます。

## 対応している記法

### イタリック体ラテン変数

`a` 〜 `z`、`A` 〜 `Z` は数式変数として KaTeX_Math-Italic で組まれます。

### 立体の数字 / 演算子 / 括弧 / 句読点

`0` 〜 `9`、`+ - = * /`、`( ) [ ] { } |`、`, . : ; ! ? @ #`。LaTeX の慣習どおり、数式モードでも数字と演算子は立体になります。

### ギリシャ文字

| 小文字 | 大文字 |
|---|---|
| `\alpha \beta \gamma \delta \epsilon \zeta \eta \theta` | `\Gamma \Delta \Theta` |
| `\iota \kappa \lambda \mu \nu \xi \omicron \pi` | `\Lambda \Xi \Pi` |
| `\rho \sigma \tau \upsilon \phi \chi \psi \omega` | `\Sigma \Upsilon \Phi \Psi \Omega` |

variant 形: `\varepsilon \vartheta \varpi \varrho \varphi`。

ソースに直接 Unicode コードポイント（`α` `Σ` など）を貼り付けても OK です。

### 関係子・二項演算子

`\le` / `\leq`、`\ge` / `\geq`、`\ne` / `\neq`、`\approx`、`\equiv`、`\propto`、`\sim`、`\simeq`、`\cong`、`\ll`、`\gg`、`\pm`、`\mp`、`\times`、`\div`、`\cdot`、`\circ`、`\bullet`、`\vee` / `\lor`、`\wedge` / `\land`、`\oplus`、`\ominus`、`\otimes`、`\odot`、`\oslash`。

### 集合・論理

`\in`、`\notin`、`\forall`、`\exists`、`\subset`、`\supset`、`\subseteq`、`\supseteq`、`\cup`、`\cap`、`\emptyset`、`\neg` / `\lnot`。

### 矢印・その他

`\rightarrow` / `\to`、`\leftarrow` / `\gets`、`\uparrow`、`\downarrow`、`\leftrightarrow`、`\Rightarrow`、`\Leftarrow`、`\Leftrightarrow`、`\mapsto`、`\partial`、`\nabla`、`\infty`、`\aleph`、`\hbar`、`\ell`、`\Re`、`\Im`、`\angle`、`\perp`、`\parallel`、`\prime`、`\ldots`、`\cdots`、`\vdots`、`\ddots`。

### 添字・上付き

`x_1`、`x^2`、`x_1^2`、`x^{n+1}`、`T_{i,j}`。複数文字のベース・添字は `{ … }` で囲みます。スクリプトは元のフォントサイズの約 70% に縮小されます。

### 分数

`\frac{分子}{分母}`。分子・分母にはさらに数式を入れ子にできます。

### 平方根

`\sqrt{中身}`。横棒は中身の幅に合わせて自動で伸びます。

### 上下限つき大演算子

`\sum_{i=0}^{n}`、`\prod_{k=1}^{n}`、`\coprod`、`\int_{0}^{\infty}`、`\iint`、`\iiint`、`\oint`、`\bigcup`、`\bigcap`、`\bigvee`、`\bigwedge`。

`\sum` `\prod` `\coprod` `\bigcup` `\bigcap` `\bigvee` `\bigwedge` は上下限を上下に積みます。`\int` 系は限界を右側に置きます。

### 絶対値

`|expr|` で `expr` を絶対値フェンスで囲みます。縦棒は内容の高さに合わせて自動伸縮します — たとえば `|\frac{1}{\frac{2}{3}}|` ではネストされた分数をぴったり覆う高さになります。

### スペーシングコマンド

`\quad`（1 em）、`\qquad`（2 em）、`\,`（細い空白、3/18 em）、`\:`（中くらいの空白、4/18 em）、`\;`（太い空白、5/18 em）、`\!`（負の細い空白、−3/18 em）。数式フェンス内でアトム間のスペースを微調整できます。

### 行列

```
$\begin{pmatrix} a & b \\ c & d \end{pmatrix}$
```

環境名: `pmatrix`（丸括弧）、`bmatrix`（角括弧）、`vmatrix`（単縦線）、`Vmatrix`（二重縦線）、フェンス無しの `matrix`。セル区切りは `&`、行区切りは `\\`。各行のセル数が揃っていない行列は parse エラーになります。

### 暗黙の乗算

`2x`、`xy`、`\alpha\beta` は隣接した因子として扱われます。`\cdot` を書く必要はありません。

## まだ対応していない記法

- ディスプレイ数式 `\[ ... \]`、`$$...$$` — 現在はインライン `$ ... $` のみ。
- ユーザー定義マクロ・`\newcommand`。
- スタイル変更 (`\textbf`、`\mathrm`、ビルトイン以外の `\mathbf` 等)。
- 数式番号、`align` / `eqnarray` 環境。
- `\begin{cases}`、`\binom`、`\overline`、`\underline`、`\hat`、`\bar`、`\vec` — アクセント・上線グリフは未収録。
- `\mathbb`、`\mathcal` などのフォント切替コマンド（グリフはカタログに収録済みだが resolver に未接続）。

未知のコマンドや parse 失敗は、render を止めずに「ノート内に元のソース文字列を表示」するフォールバックになります。

## エラーとフォールバック

| 原因 | 動作 |
|---|---|
| `$ ... $` 内の parse エラー | フェンスを `$expr$` の literal として表示 |
| 未知の `\command` | 該当コマンドからグリフを生成せず、周囲は通常通り描画 |
| グリフ未収録の Unicode 文字 | その文字は run から落とされる |

`$` を含まない平文ノートは従来のテキスト経路で描画されます。数式タイプセットはフェンス単位の opt-in です。

## ライセンス上の注意

同梱グリフデータは KaTeX (SIL OFL-1.1) の Modified Version です（フォーマット変更は OFL §5）。本数式層をリンクする全配布物に attribution が付随します（`THIRD_PARTY_NOTICES.md` を参照）。フォントファイル名や Reserved Font Name "KaTeX" は識別子に使っていません。
