# Inline math (`$...$` fences in note text)

Aelm renders mathematical expressions inside [note](en-DSL-Notes.md) bodies through a vendored [RaTeX](https://github.com/erweixin/RaTeX) typesetter — KaTeX-grade coverage of LaTeX math. Wrap any expression in single `$` fences inside a note string and aelm will typeset it inline.

## Syntax — write LaTeX directly

Aelm string literals do **not** process backslash escapes. Write LaTeX commands with a single `\`, not `\\`:

```aelm
notes {
    N1: note "$f_c = \frac{1}{2\pi RC}$" place: (0, 0)
    N2: note "$\tau = RC$" place: (0, 4)
    N3: note "$E = \frac{1}{2} CV^2$" place: (0, 8)
}
```

| Construct | LaTeX command | Example |
|---|---|---|
| Stacked fraction | `\frac{a}{b}` | `\frac{1}{2\pi RC}` |
| Square root | `\sqrt{x}` | `\sqrt{R^2 + (\omega L)^2}` |
| Sum / integral / product | `\sum`, `\int`, `\prod` | `\sum_{k=0}^{N-1} x_k` |
| Greek letter | `\pi`, `\omega`, `\tau`, `\theta`, ... | `j\omega L` |
| Subscript / superscript | `_`, `^` | `f_c`, `V^2`, `V_{out}` |
| Operator | `\cdot`, `\approx`, `\propto`, `\le`, `\ge` | `X_C \approx \frac{1}{\omega C}` |
| Matrix | `\begin{pmatrix}...\end{pmatrix}` | `\begin{pmatrix} a & b \\ c & d \end{pmatrix}` |

Any KaTeX-compatible expression should work — see the [KaTeX function reference](https://katex.org/docs/supported.html).

## Mixing plain text and math

Plain text outside `$...$` flows around the math fragments inline:

```aelm
notes {
    N1: note "Cutoff: $f_c = \frac{1}{2\pi RC}$" place: (0, 0)
    N2: note "Stored: $E = \frac{1}{2} CV^2$" place: (0, 4)
}
```

The note card silhouette grows to enclose every glyph — `text_align: center` / `right` work too.

## Multi-line notes

Math fences are valid inside multi-line bracket bodies:

```aelm
notes {
    N1: note [
        Time domain: $v(t) = V_0 \sin(\omega t)$
        Frequency:   $|H(j\omega)| = \frac{1}{\sqrt{1 + (\omega RC)^2}}$
    ] place: (0, 0)
}
```

## Errors degrade visibly

If RaTeX rejects an expression (unbalanced braces, unknown command, unsupported environment), the renderer surfaces the literal `$expr$` text in the output so you can see exactly what was rejected. This is intentional — silent fallback would hide migration mistakes.

## Where math is rendered

| Surface | Status |
|---|---|
| `aelm render --format svg` | ✅ Full LaTeX output |
| `aelm render --format png` | ✅ Full LaTeX output (rasterised via tiny-skia) |
| VSCode WebView canvas | 🚧 Math fragments currently drop on the canvas backend; tracked as a follow-up. CLI exports are unaffected. |

## Showcase

`examples/math-showcase.aelm` exercises stacked fractions, growing radicals, sums with limits, integrals, matrices, and Greek letters. Render it to see the supported coverage.

```bash
aelm render examples/math-showcase.aelm --format svg -o math-showcase.svg
```

## See also

- [DSL Notes](en-DSL-Notes.md) — note block + inline syntax
- [Style Reference](en-Style-Reference.md) — `font_size`, `fill`, `text_align` cascade onto math too
- KaTeX function reference: <https://katex.org/docs/supported.html>
