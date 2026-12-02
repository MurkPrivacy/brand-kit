# Color pairings

Which foreground and background combinations from the [palette](../README.md#colors) are readable. Contrast ratios are calculated with the WCAG 2.1 relative luminance formula from the hex values in [`colors.json`](../colors.json) and rounded to two decimals. WCAG asks for at least 4.5:1 for body text, 3:1 for large text (about 24px, or 19px bold) and for interface graphics.

Murk Privacy is a dark brand. Text is silt, the accent is lichen, and backgrounds step from deep through murk and card to muted.

## Approved pairings

| Foreground | Background | Ratio | Use for |
| --- | --- | --- | --- |
| Silt `#e2ddcc` | Murk `#0d120f` | 13.91 | Body text, the mark |
| Silt `#e2ddcc` | Deep `#080b09` | 14.54 | Body text in footers and wells |
| Silt `#e2ddcc` | Card `#141b17` | 12.89 | Body text on cards |
| Silt `#e2ddcc` | Muted `#1d2621` | 11.43 | Text in inputs and hover states |
| Sub `#969a8b` | Murk `#0d120f` | 6.57 | Secondary text |
| Sub `#969a8b` | Deep `#080b09` | 6.87 | Secondary text in footers |
| Sub `#969a8b` | Card `#141b17` | 6.08 | Secondary text on cards |
| Sub `#969a8b` | Muted `#1d2621` | 5.40 | Secondary text on muted fills |
| Lichen `#c6cf74` | Murk `#0d120f` | 11.33 | Accents, highlights, links, any size |
| Lichen text `#cdd680` | Murk `#0d120f` | 12.18 | Links and accent text in body copy |
| Lichen text `#cdd680` | Card `#141b17` | 11.28 | Links and accent text on cards |
| Murk `#0d120f` | Lichen `#c6cf74` | 11.33 | Text on a solid lichen fill, such as buttons and badges |
| Deep `#080b09` | Lichen `#c6cf74` | 11.84 | Text on a lichen fill, alternative |
| Murk `#0d120f` | Silt `#e2ddcc` | 13.91 | The murk mark on silt, text on a silt fill |

## Do not use for text

| Foreground | Background | Ratio | Why |
| --- | --- | --- | --- |
| Line `#2e3a33` | Murk `#0d120f` | 1.59 | Below 3:1. Line is for borders and dividers only |
| Line `#2e3a33` | Card `#141b17` | 1.48 | Below 3:1. Line is for borders and dividers only |
| Silt `#e2ddcc` | Lichen `#c6cf74` | 1.23 | Below 3:1. Do not put silt text on a lichen fill. Use murk |
| Sub `#969a8b` | Lichen `#c6cf74` | 1.73 | Below 3:1. Do not put secondary text on a lichen fill |

Murk on a lichen fill is 11.33 and is the pairing for buttons and badges with a lichen background.

## Rules of thumb

1. Body text is silt on murk. Secondary text is sub, never a darker gray.
2. Lichen is the only accent. Use it sparingly, for one action or one highlight per view.
3. Use lichen text `#cdd680` for links and accent text in running copy, and lichen `#c6cf74` for fills and large accents.
4. Line is a border color. Do not set text in it.
5. Do not place the mark on a lichen fill. Use a plain murk, deep or silt background, as in the [usage rules](../README.md#usage).
6. Use the `--murk-` tokens from [`tokens.css`](../tokens.css) so the pairing is chosen by token and not by memory.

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
