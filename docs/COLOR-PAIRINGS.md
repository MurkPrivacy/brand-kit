# Color pairings

Which foreground and background combinations from the [palette](../README.md#colors) are readable. Contrast ratios are calculated with the WCAG 2.1 relative luminance formula from the hex values in [`colors.json`](../colors.json) and rounded to two decimals. WCAG asks for at least 4.5:1 for body text, 3:1 for large text (about 24px, or 19px bold) and for interface graphics.

## Approved pairings

| Foreground | Background | Ratio | Use for |
| --- | --- | --- | --- |
| Ink `#11131a` | Surface `#f4f5f7` | 17.01 | Body text on light |
| Surface `#f4f5f7` | Ink `#11131a` | 17.01 | Body text on dark |
| Sub `#5b6170` | Surface `#f4f5f7` | 5.68 | Secondary text on light |
| Sub `#5b6170` | White `#ffffff` | 6.20 | Secondary text on white |
| Accent on light `#0f766e` | Surface `#f4f5f7` | 5.02 | Links and accent text on light, any size |
| Accent on light `#0f766e` | White `#ffffff` | 5.47 | Links and accent text on white |
| Ink `#11131a` | Accent `#2fd1b2` | 9.62 | Text on a solid mint fill, such as buttons and badges |
| Accent `#2fd1b2` | Ink `#11131a` | 9.62 | Links and accents on dark, any size |
| Accent `#2fd1b2` | Logo brown `#512b1c` | 6.36 | Accents on brown panels |
| Surface `#f4f5f7` | Logo brown `#512b1c` | 11.24 | Text on brown panels |
| Logo cream `#f7ede4` | Logo brown `#512b1c` | 10.62 | The "#" on its square |

## Do not use for text

| Foreground | Background | Ratio | Why |
| --- | --- | --- | --- |
| Accent `#2fd1b2` | Surface `#f4f5f7` | 1.77 | Below 3:1, fails even for large text. Use Accent on light instead |
| White `#ffffff` | Accent `#2fd1b2` | 1.93 | Below 3:1. Do not put white text on a mint fill. Use Ink on the mint fill |
| Sub `#5b6170` | Ink `#11131a` | 2.99 | Below 3:1. Do not use secondary text on dark |

Ink on an Accent fill is 9.62 and is the pairing for buttons and badges with a mint background.

## Rules of thumb

1. On light backgrounds, accent text uses `#0f766e`. On dark backgrounds it uses mint `#2fd1b2`.
2. Mint `#2fd1b2` on a light background is for large decorative shapes only, never for text or thin lines.
3. Do not place the logo on a mint fill. Use a plain light or dark background, as in the [usage rules](../README.md#usage).
4. Use `--hp-accent-on-light` and `--hp-accent` from [`tokens.css`](../tokens.css) so the pairing is chosen by token and not by memory.

## Reproducing the numbers

```
channel = value / 255
linear  = channel / 12.92                      if channel <= 0.03928
        = ((channel + 0.055) / 1.055) ^ 2.4    otherwise
L       = 0.2126 * R + 0.7152 * G + 0.0722 * B
ratio   = (L_lighter + 0.05) / (L_darker + 0.05)
```

If a color in `colors.json` changes, recalculate this page.

A short script that does the same calculation:

```python
def luminance(hex_color):
    rgb = [int(hex_color[i:i + 2], 16) / 255 for i in (1, 3, 5)]
    lin = [c / 12.92 if c <= 0.03928 else ((c + 0.055) / 1.055) ** 2.4 for c in rgb]
    return 0.2126 * lin[0] + 0.7152 * lin[1] + 0.0722 * lin[2]

def ratio(a, b):
    hi, lo = sorted((luminance(a), luminance(b)), reverse=True)
    return round((hi + 0.05) / (lo + 0.05), 2)
```
