# Logo sizes and clear space

The mark files in [`logo/`](../logo) are square. This page turns the rules in the [README](../README.md#usage) into pixel values and says which file to pick for a given display size. It adds no new rules.

The mark is an eddy: one heavy spiral, a current turning inward that draws whatever falls into it below the surface. Use it in one color, silt on murk or murk on silt.

## Rules this page uses

- Clear space is at least one quarter of the mark width on every side.
- The minimum size is 16px wide on screen. Under 32px, use `logo/murk-mark-small.svg`, which has heavier strokes.
- Scale proportionally, and do not enlarge a raster file past its own pixel size.
- Prefer the SVG wherever the format allows it.

## Files

| File | Pixels | Use |
| --- | --- | --- |
| `logo/murk-mark-light.svg` | vector | Silt mark, on murk, deep or other dark backgrounds |
| `logo/murk-mark.svg` | vector | Murk mark, on silt or other light backgrounds |
| `logo/murk-mark-small.svg` | vector | Silt mark with heavier strokes, 16 to 31px |
| `logo/murk-wordmark.svg` | vector | Silt wordmark, mark and name together |
| `logo/favicon.svg`, `logo/favicon.ico` | vector, 16 / 32 / 48 | Browser favicon |
| `logo/murk-avatar-400.png` | 400 x 400 | Profile image |
| `logo/murk-tile-{size}.png` | 32, 64, 180, 192, 256, 512, 1024 | Silt mark on a murk tile with rounded corners, app and touch icons |
| `logo/murk-mark-{size}.png` | 32, 64, 180, 192, 256, 512, 1024 | Silt mark on a transparent background, for dark backgrounds |

The tile files already contain their own murk background and rounded corners. Place them as they are.

## Clear space per file

At the native size of each file, one quarter of the width is:

| Size | Clear space on each side |
| --- | --- |
| 32 | 8px |
| 64 | 16px |
| 180 | 45px |
| 192 | 48px |
| 256 | 64px |
| 512 | 128px |
| 1024 | 256px |

At other sizes clear space scales with the mark. At the 16px minimum, clear space is 4px, so the smallest footprint including clear space is 24px wide.

```css
.mark {
  width: 48px;
  height: 48px;
  margin: 12px; /* one quarter of 48px */
}
```

Clear space is empty. Do not put text, other marks or the edge of the container inside it.

## Which file for which size

Pick the smallest raster file that is at least as wide as the display width in device pixels. A file shown smaller than its own size stays sharp. A file stretched past its own size goes soft.

| Displayed width (CSS px) | At 1x density | At 2x density |
| --- | --- | --- |
| 16 to 31 | `murk-mark-small.svg` | `murk-mark-small.svg` |
| 32 | `murk-mark-32.png` | `murk-mark-64.png` |
| 48 | `murk-mark-64.png` | `murk-mark-180.png` |
| 64 | `murk-mark-64.png` | `murk-mark-180.png` |
| 96 | `murk-mark-180.png` | `murk-mark-192.png` |
| 128 | `murk-mark-180.png` | `murk-mark-256.png` |
| 256 | `murk-mark-256.png` | `murk-mark-512.png` |
| 512 | `murk-mark-512.png` | `murk-mark-1024.png` |

For print and anything larger than 1024px, use the SVG. The same table applies to the `murk-tile-` files.

```html
<img src="murk-mark-64.png"
     srcset="murk-mark-64.png 1x, murk-mark-180.png 2x"
     width="48" height="48" alt="Murk Privacy mark">
```

Always set `width` and `height` to the same value so the mark is not stretched.

## Below the minimum

Under 16px the spiral stops reading. Do not shrink the mark further. Use `logo/favicon.ico`, which is drawn for 16, 32 and 48px, where a tab or a list needs an icon at that size, and write the name "Murk Privacy" in text next to it if the context needs to say who it is.

## Checklist

1. The file is one of the originals in this kit.
2. The displayed width is 16px or more, and the small mark is used under 32px.
3. Width and height are equal.
4. A quarter of the width is free on every side.
5. The mark is one color on a plain background.

For profile images, headers and post images, see [SOCIAL-IMAGES.md](SOCIAL-IMAGES.md). It lists the size of each format and the file to start from.
