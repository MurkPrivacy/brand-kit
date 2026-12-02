<div align="center">

<img src="logo/murk-mark-light.svg" alt="Murk Privacy mark" width="128" height="128">

# Murk Privacy Brand Kit

Logo, colors and typography for referencing Murk Privacy.

</div>

Murk Privacy is the privacy layer of Elysium, currently pre-launch: a protocol where accounts, payments, swaps, assets and apps are private by default. Website: https://murkprivacy.xyz. This kit is for press, integrators, community members and anyone who needs to show the Murk Privacy name or logo correctly. The protocol itself is described in the [protocol spec](https://github.com/MurkPrivacy/protocol-spec).

## Logo

The mark is an eddy: one heavy spiral, a current turning inward that draws whatever falls into it below the surface. Use it in one color, silt on murk or murk on silt.

| Preview | File | Use |
| --- | --- | --- |
| <img src="logo/murk-mark-light.svg" width="64" alt="Silt mark"> | `logo/murk-mark-light.svg` | Silt mark, for murk and other dark backgrounds |
| <img src="logo/murk-mark.svg" width="64" alt="Murk mark" style="background:#e2ddcc"> | `logo/murk-mark.svg` | Murk mark, for silt and other light backgrounds |
| <img src="logo/murk-mark-small.svg" width="32" alt="Small mark"> | `logo/murk-mark-small.svg` | Silt mark with heavier strokes, for sizes under 32px |
| <img src="logo/murk-wordmark.svg" width="128" alt="Wordmark"> | `logo/murk-wordmark.svg` | Silt wordmark, mark and name set together |
| | `logo/favicon.svg`, `logo/favicon.ico` | Browser favicon |
| <img src="logo/murk-avatar-400.png" width="64" alt="Avatar"> | `logo/murk-avatar-400.png` | Profile image, 400 x 400 |
| <img src="logo/murk-tile-256.png" width="64" alt="Tile"> | `logo/murk-tile-{32,64,180,192,256,512,1024}.png` | Silt mark on a murk tile, app and touch icons |
| | `logo/murk-mark-{32,64,180,192,256,512,1024}.png` | Silt mark on a transparent background |
| <img src="social/og.png" width="128" alt="Social card"> | `social/og.png` | Link preview card, 1200 x 630 |

## Usage

### Do

- Use the mark in one color: silt `#e2ddcc` on murk `#0d120f`, or murk on silt.
- Keep clear space around the mark equal to at least one quarter of its width on every side.
- Keep the minimum size at 16px wide on screen, and use `murk-mark-small.svg` under 32px.
- Scale it proportionally.
- Place it on plain murk, deep or silt backgrounds.
- Use the original files from this kit.

Pixel values for clear space and a guide to picking a file by size are in [docs/LOGO-SIZES.md](docs/LOGO-SIZES.md).

### Do not

- Do not recolor the mark, and do not use lichen or any other color for it.
- Do not stretch, squash, rotate, mirror or skew it.
- Do not add shadows, outlines, glows, gradients or effects.
- Do not place it on photos, gradients or patterns. Use a plain background.
- Do not crop it or place other marks inside the clear space.
- Do not redraw the spiral or animate it into another shape.
- Do not use it in a way that suggests endorsement, partnership or affiliation that does not exist.

### Before you publish

- [ ] The mark is one color, silt on murk or murk on silt, and at least 16px wide.
- [ ] Clear space is at least a quarter of the mark width on every side.
- [ ] The file is an original from this kit, scaled proportionally.
- [ ] The name is written Murk Privacy.
- [ ] Nothing suggests endorsement, partnership or affiliation that does not exist.
- [ ] Any description of the project says it is pre-launch and at the spec stage. Approved wording is in [docs/BOILERPLATE.md](docs/BOILERPLATE.md).

Sizes and layout rules for profile images, headers and post images are in [docs/SOCIAL-IMAGES.md](docs/SOCIAL-IMAGES.md).

## Colors

| Name | Hex | Usage |
| --- | --- | --- |
| Murk | `#0d120f` | Page background, the tile behind the mark |
| Deep | `#080b09` | Below-the-surface background, footers, wells |
| Card | `#141b17` | Cards and raised panels |
| Muted | `#1d2621` | Inputs, hover states, subtle fills |
| Line | `#2e3a33` | Borders and dividers. Not for text |
| Silt | `#e2ddcc` | Primary text, the mark on murk |
| Sub | `#969a8b` | Secondary text |
| Lichen | `#c6cf74` | The one accent. Solid fills with murk text, highlights |
| Lichen text | `#cdd680` | Lichen as text and links on murk |

Murk Privacy is a dark brand. Machine-readable tokens are in [`colors.json`](colors.json) and [`tokens.css`](tokens.css). Contrast ratios and which colors to pair for text are in [docs/COLOR-PAIRINGS.md](docs/COLOR-PAIRINGS.md).

## Typography

| Role | Font | Notes |
| --- | --- | --- |
| Display | Newsreader | Headlines, weight 500 |
| Body | Bricolage Grotesque | Body copy, buttons, navigation |
| Labels | JetBrains Mono | Small uppercase labels, code, numbers in tables |

All three fonts are open source and available from common font libraries. Use the system fallbacks in `tokens.css` if they fail to load.

Casing, fallbacks and do and do not rules for type are in [docs/TYPOGRAPHY.md](docs/TYPOGRAPHY.md).

## Design tokens

[`colors.json`](colors.json) holds the palette, fonts and logo rules as JSON. [`tokens.css`](tokens.css) holds the same values as CSS custom properties, prefixed `--murk-`. Keep the two files in sync. Run `python3 scripts/check-tokens.py` after editing either one. It lists any value that differs.

| Token | Value |
| --- | --- |
| `--murk-murk` | `#0d120f` |
| `--murk-deep` | `#080b09` |
| `--murk-card` | `#141b17` |
| `--murk-muted` | `#1d2621` |
| `--murk-line` | `#2e3a33` |
| `--murk-silt` | `#e2ddcc` |
| `--murk-sub` | `#969a8b` |
| `--murk-lichen` | `#c6cf74` |
| `--murk-lichen-text` | `#cdd680` |
| `--murk-font-display` | Newsreader, then ui-serif, Georgia, serif |
| `--murk-font-body` | Bricolage Grotesque, then ui-sans-serif, system-ui, sans-serif |
| `--murk-font-mono` | JetBrains Mono, then ui-monospace, SFMono-Regular, monospace |
| `--murk-logo-min-width` | `16px` |

```css
@import url("tokens.css");

body {
  background: var(--murk-murk);
  color: var(--murk-silt);
  font-family: var(--murk-font-body);
}

h1 {
  font-family: var(--murk-font-display);
  font-weight: 500;
}

a {
  color: var(--murk-lichen-text);
}

.label {
  font-family: var(--murk-font-mono);
  text-transform: uppercase;
}
```

The fonts are not bundled in the kit. Load them from a font library, or the fallbacks apply.

## Descriptions

Approved one-line, one-sentence and paragraph descriptions, plus the status line to use with them, are in [docs/BOILERPLATE.md](docs/BOILERPLATE.md).

## Name

- Write **Murk Privacy**: two words, capital M and P.
- Do not write MurkPrivacy, Murkprivacy, murk privacy or Murk-Privacy in running text.
- **MURK PRIVACY** in all capitals is allowed in monospace labels only.
- The X handle and GitHub organization are written `MurkPrivacy`, exactly as registered.

## Files

```
brand-kit/
  README.md
  LICENSE.md
  colors.json
  tokens.css
  scripts/
    check-tokens.py
  docs/
    BOILERPLATE.md
    COLOR-PAIRINGS.md
    LOGO-SIZES.md
    SOCIAL-IMAGES.md
    TYPOGRAPHY.md
  logo/
    murk-mark.svg
    murk-mark-light.svg
    murk-mark-small.svg
    murk-wordmark.svg
    favicon.svg
    favicon.ico
    murk-avatar-400.png
    murk-tile-{32,64,180,192,256,512,1024}.png
    murk-mark-{32,64,180,192,256,512,1024}.png
  social/
    og.png
```

## License

See [LICENSE.md](LICENSE.md). In short: the logo and name are trademarks of the project. You may use them to refer to Murk Privacy. You may not use them to imply endorsement.
