# DSL Math (Inline LaTeX-like Typesetting)

> :book: [日本語版はこちら](ja-DSL-Math)

Aelm typesets a subset of LaTeX math inside any note body. Anything between `$ ... $` is treated as a math fence: the renderer parses it, lays it out using KaTeX-derived metrics, and emits proper italic variables, upright digits/operators, Greek letters, and structures like fractions, square roots, big operators, and matrices.

Glyphs are vendored at build time from the SIL OFL-1.1 KaTeX fonts. No font file is shipped with the binary — only the extracted glyph outlines we actually use.

## Quick example

```
notes {
    N_QUAD: note "Quadratic: $x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$"
        place: (0, 0)
        style { font_size: 3.5; }
}
```

`examples/math-showcase.aelm` exercises every category below.

## Backslashes — single, not double

Aelm string literals do not interpret backslash escapes. Write LaTeX commands with a single backslash:

```
"$\frac{1}{2}$"   // ✓ correct — typeset as a fraction
"$\\frac{1}{2}$"  // ✗ wrong — the math layer sees the literal characters
```

This is the opposite of the convention in JSON / TOML / many programming languages, so it surprises authors coming from those formats.

## Mixed text and math

A note line may freely mix plain text and math fences:

```
"Sum: $\sum_{i=1}^{n} i = \frac{n(n+1)}{2}$ for n >= 1"
```

The plain segments use the regular note font; only the `$ ... $` runs go through the math typesetter. Bbox / card sizing widen automatically when math contributes more ascent (numerators, big-op upper limits) or descent (denominators, lower limits) than the regular font would.

## What's supported

### Italic Latin variables

`a` … `z` and `A` … `Z` typeset as italic math variables (KaTeX_Math-Italic).

### Upright digits / operators / brackets / punctuation

`0` … `9`, `+ - = * /`, `( ) [ ] { } |`, `, . : ; ! ? @ #`. These are rendered upright in KaTeX_Main-Regular, matching the LaTeX convention that numbers and operators in math mode stay upright.

### Greek letters

| Lower | Upper |
|---|---|
| `\alpha \beta \gamma \delta \epsilon \zeta \eta \theta` | `\Gamma \Delta \Theta` |
| `\iota \kappa \lambda \mu \nu \xi \omicron \pi` | `\Lambda \Xi \Pi` |
| `\rho \sigma \tau \upsilon \phi \chi \psi \omega` | `\Sigma \Upsilon \Phi \Psi \Omega` |

Variant forms: `\varepsilon \vartheta \varpi \varrho \varphi`.

You may also paste the Unicode codepoint directly (e.g. `α`, `Σ`).

### Relations and binary operators

`\le` / `\leq`, `\ge` / `\geq`, `\ne` / `\neq`, `\approx`, `\equiv`, `\propto`, `\sim`, `\simeq`, `\cong`, `\ll`, `\gg`, `\pm`, `\mp`, `\times`, `\div`, `\cdot`, `\circ`, `\bullet`, `\vee` / `\lor`, `\wedge` / `\land`, `\oplus`, `\ominus`, `\otimes`, `\odot`, `\oslash`.

### Set / logic

`\in`, `\notin`, `\forall`, `\exists`, `\subset`, `\supset`, `\subseteq`, `\supseteq`, `\cup`, `\cap`, `\emptyset`, `\neg` / `\lnot`.

### Arrows and miscellaneous

`\rightarrow` / `\to`, `\leftarrow` / `\gets`, `\uparrow`, `\downarrow`, `\leftrightarrow`, `\Rightarrow`, `\Leftarrow`, `\Leftrightarrow`, `\mapsto`, `\partial`, `\nabla`, `\infty`, `\aleph`, `\hbar`, `\ell`, `\Re`, `\Im`, `\angle`, `\perp`, `\parallel`, `\prime`, `\ldots`, `\cdots`, `\vdots`, `\ddots`.

### Subscripts and superscripts

`x_1`, `x^2`, `x_1^2`, `x^{n+1}`, `T_{i,j}`. Multiple-character bases / scripts must be wrapped in `{ … }`. Scripts are scaled to ~70% of the surrounding font size.

### Fractions

`\frac{numerator}{denominator}`. Either arm can itself contain math.

### Square roots

`\sqrt{radicand}`. The vinculum auto-extends over the radicand.

### Big operators with limits

`\sum_{i=0}^{n}`, `\prod_{k=1}^{n}`, `\coprod`, `\int_{0}^{\infty}`, `\iint`, `\iiint`, `\oint`, `\bigcup`, `\bigcap`, `\bigvee`, `\bigwedge`.

`\sum`, `\prod`, `\coprod`, `\bigcup`, `\bigcap`, `\bigvee`, `\bigwedge` stack their limits above and below; `\int` and friends place limits on the right.

### Absolute value

`|expr|` typesets as an absolute-value fence around `expr`. The vertical bars auto-size to span the content height — for example `|\frac{1}{\frac{2}{3}}|` produces bars that cover the nested fraction exactly.

### Spacing commands

`\quad` (1 em), `\qquad` (2 em), `\,` (thin space, 3/18 em), `\:` (medium space, 4/18 em), `\;` (thick space, 5/18 em), `\!` (negative thin space, −3/18 em). These work inside math fences to fine-tune spacing between atoms.

### Matrices

```
$\begin{pmatrix} a & b \\ c & d \end{pmatrix}$
```

Environments: `pmatrix` (parens), `bmatrix` (brackets), `vmatrix` (single bars), `Vmatrix` (double bars), and unfenced `matrix`. Cells are separated by `&`; rows by `\\`. Rows must be the same width — ragged matrices fail to parse.

### Implicit multiplication

`2x`, `xy`, `\alpha\beta` are treated as juxtaposed factors. No explicit operator is required.

## What's not supported (yet)

- Display-mode `\[ ... \]` and double-dollar `$$...$$` — only inline `$ ... $`.
- Custom macros / `\newcommand`.
- Style-changing commands (`\textbf`, `\mathrm`, `\mathbf` outside the small built-in set).
- Equation numbering, alignment environments (`align`, `eqnarray`).
- `\begin{cases}`, `\binom`, `\overline`, `\underline`, `\hat`, `\bar`, `\vec` — accent / overline glyphs are not in the catalog yet.
- `\mathbb`, `\mathcal` font-switching commands (glyphs are in the catalogue but not yet wired to the resolver).

Unknown commands and unparseable fences fall back to the literal source text inside the note (so the author can see what was rejected) instead of crashing the render.

## Errors and fallback

| Cause | Behaviour |
|---|---|
| Parse error inside `$ ... $` | The fence renders as the literal `$expr$` text |
| Unknown `\command` (no glyph) | The command emits no glyph; surrounding atoms still render |
| Unicode character with no glyph | The character is dropped from the run |

Plain notes with no `$` continue to render through the legacy text path — math typesetting is opt-in per fence.

## Licensing note

The bundled glyph data is a Modified Version of the KaTeX SIL OFL-1.1 fonts (format change is OFL §5). Attribution travels with every binary that links the math layer; see `THIRD_PARTY_NOTICES.md` in the distribution. The font filenames and the Reserved Font Name "KaTeX" never appear in our identifiers.
