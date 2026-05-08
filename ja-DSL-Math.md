# インライン数式 (note 内 `$...$` フェンス)

Aelm は [note](ja-DSL-Notes.md) 本文中の数式を、ベンダリングした [RaTeX](https://github.com/erweixin/RaTeX) で組版する — KaTeX 相当の LaTeX 数式カバレッジ。note 文字列の中で `$` 一対で囲った式は、aelm がインラインで美しく組版する。

## 書き方 — LaTeX をそのまま書く

aelm の文字列リテラルは **バックスラッシュエスケープを処理しない**。LaTeX コマンドはバックスラッシュ 1 個でそのまま書く (`\\` ではない):

```aelm
notes {
    N1: note "$f_c = \frac{1}{2\pi RC}$" place: (0, 0)
    N2: note "$\tau = RC$" place: (0, 4)
    N3: note "$E = \frac{1}{2} CV^2$" place: (0, 8)
}
```

| 構造 | LaTeX コマンド | 例 |
|---|---|---|
| 縦組分数 | `\frac{a}{b}` | `\frac{1}{2\pi RC}` |
| 平方根 | `\sqrt{x}` | `\sqrt{R^2 + (\omega L)^2}` |
| 総和・積分・総積 | `\sum`, `\int`, `\prod` | `\sum_{k=0}^{N-1} x_k` |
| ギリシャ文字 | `\pi`, `\omega`, `\tau`, `\theta`, ... | `j\omega L` |
| 添字・上付き | `_`, `^` | `f_c`, `V^2`, `V_{out}` |
| 演算子 | `\cdot`, `\approx`, `\propto`, `\le`, `\ge` | `X_C \approx \frac{1}{\omega C}` |
| 行列 | `\begin{pmatrix}...\end{pmatrix}` | `\begin{pmatrix} a & b \\ c & d \end{pmatrix}` |

KaTeX 互換のあらゆる式が動く — [KaTeX 関数リファレンス](https://katex.org/docs/supported.html) を参照。

## プレーンテキストと数式の混在

`$...$` の外側のテキストは数式の前後にインラインで流れる:

```aelm
notes {
    N1: note "カットオフ周波数: $f_c = \frac{1}{2\pi RC}$" place: (0, 0)
    N2: note "蓄積エネルギー: $E = \frac{1}{2} CV^2$" place: (0, 4)
}
```

note カードの輪郭は数式グリフ全体を完全に囲うように広がる — `text_align: center` / `right` も同じ。

## 複数行 note

複数行ブラケット記法の中でも数式フェンスが使える:

```aelm
notes {
    N1: note [
        時間領域: $v(t) = V_0 \sin(\omega t)$
        周波数応答: $|H(j\omega)| = \frac{1}{\sqrt{1 + (\omega RC)^2}}$
    ] place: (0, 0)
}
```

## エラー時はリテラル表示にフォールバック

RaTeX がパースに失敗した場合 (括弧の不整合、未知のコマンド、未対応の環境)、レンダラはリテラルの `$expr$` を出力する。これは意図的 — 静かにフォールバックするとマイグレーションの修正漏れに気付けない。

## 描画される面

| 出力 | 状態 |
|---|---|
| `aelm render --format svg` | ✅ 完全な LaTeX 出力 |
| `aelm render --format png` | ✅ 完全な LaTeX 出力 (tiny-skia 経由でラスタ化) |
| VSCode WebView canvas | 🚧 現在 canvas バックエンドでは数式フラグメントが描画されない (no-op)。後続作業で `Path2D` 経由に対応予定。CLI 出力は影響なし。 |

## サンプル

`examples/math-showcase.aelm` で縦組分数、伸びる根号、limits 付き総和、積分、行列、ギリシャ文字を一通り試せる:

```bash
aelm render examples/math-showcase.aelm --format svg -o math-showcase.svg
```

## 関連

- [DSL Notes](ja-DSL-Notes.md) — note ブロック + インライン構文
- [Style Reference](ja-Style-Reference.md) — `font_size`, `fill`, `text_align` の cascade は数式にも適用
- KaTeX 関数リファレンス: <https://katex.org/docs/supported.html>
