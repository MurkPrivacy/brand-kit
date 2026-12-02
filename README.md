<div align="center">

<img src="logo/logo-192.png" alt="Murk Privacy logo" width="128" height="128">

# Murk Privacy Brand Kit

Logo, colors and typography for referencing Murk Privacy.

</div>

Murk Privacy is the privacy layer of Elysium, currently pre-launch: a protocol where accounts, payments, swaps, assets and apps are private by default. Website: https://murkprivacy.xyz. This kit is for press, integrators, community members and anyone who needs to show the Murk Privacy name or logo correctly. The protocol itself is described in the [protocol spec](https://github.com/MurkPrivacy/protocol-spec).

## Logo

The mark is a cream, stylized "#" on a dark brown square. The brown square is part of the logo. Always use the logo with its square.

| Preview | File | Use |
| --- | --- | --- |
| <img src="logo/logo-32.png" width="32" alt="32px"> | `logo/logo-32.png` | Small icon, tab, list item |
| <img src="logo/logo-64.png" width="64" alt="64px"> | `logo/logo-64.png` | Small avatar |
| <img src="logo/logo-180.png" width="90" alt="180px"> | `logo/logo-180.png` | Touch icon |
| <img src="logo/logo-192.png" width="96" alt="192px"> | `logo/logo-192.png` | App icon, profile image |
| <img src="logo/logo-256.webp" width="128" alt="256px"> | `logo/logo-256.webp` | Web, lightweight |
| <img src="logo/logo-512.png" width="128" alt="512px"> | `logo/logo-512.png` | Large icon |
| <img src="logo/logo-1254.png" width="128" alt="original"> | `logo/logo-1254.png` | Original master, print and large formats |
| | `logo/favicon.ico` | Browser favicon |

## Usage

### Do

- Keep clear space around the logo equal to at least one quarter of its width on every side.
- Keep the minimum size at 24px wide on screen.
- Scale it proportionally.
- Place it on plain light or dark backgrounds.
- Use the original files from this kit.

Pixel values for clear space and a guide to picking a file by size are in [docs/LOGO-SIZES.md](docs/LOGO-SIZES.md).

### Do not

- Do not recolor the mark or the square.
- Do not stretch, squash, rotate or skew it.
- Do not add shadows, outlines, glows or effects.
- Do not remove the brown square and place the bare "#" on a busy background. On photos, gradients or patterns, the brown square must stay.
- Do not crop it or place other marks inside the clear space.
- Do not use it in a way that suggests endorsement, partnership or affiliation that does not exist.

### Before you publish

- [ ] The logo includes its brown square and is at least 24px wide.
- [ ] Clear space is at least a quarter of the logo width on every side.
- [ ] The file is an original from this kit, scaled proportionally.
- [ ] The name is written Murk Privacy.
- [ ] Nothing suggests endorsement, partnership or affiliation that does not exist.
- [ ] Any description of the project says it is pre-launch and at the spec stage. Approved wording is in [docs/BOILERPLATE.md](docs/BOILERPLATE.md).

Sizes and layout rules for profile images, headers and post images are in [docs/SOCIAL-IMAGES.md](docs/SOCIAL-IMAGES.md).

## Colors

| Name | Hex | Usage |
| --- | --- | --- |
| Logo brown | `#512b1c` | Logo square, dark brown panels |
| Logo cream | `#f7ede4` | The "#" mark on the logo square |
| Accent (mint) | `#2fd1b2` | Solid fills with ink text, highlights and links on dark |
| Accent, text on light | `#0f766e` | Accent text and links on light backgrounds (passes contrast) |
| Ink | `#11131a` | Primary text on light, page background on dark, text on mint fills |
| Surface | `#f4f5f7` | Light page and card background |
| Sub | `#5b6170` | Secondary text on light backgrounds |

Machine-readable tokens are in [`colors.json`](colors.json) and [`tokens.css`](tokens.css). Contrast ratios and which colors to pair for text are in [docs/COLOR-PAIRINGS.md](docs/COLOR-PAIRINGS.md).

## Typography

| Role | Font | Notes |
| --- | --- | --- |
| Display and body | Bricolage Grotesque | Headlines, body copy, buttons |
| Labels | JetBrains Mono | Small uppercase labels, code, numbers in tables |

Both fonts are open source and available from common font libraries. Use a system sans-serif as the fallback.

Casing, fallbacks and do and do not rules for type are in [docs/TYPOGRAPHY.md](docs/TYPOGRAPHY.md).

## Design tokens

[`colors.json`](colors.json) holds the palette, fonts and logo rules as JSON. [`tokens.css`](tokens.css) holds the same values as CSS custom properties, prefixed `--hp-`. Keep the two files in sync. Run `python3 scripts/check-tokens.py` after editing either one. It lists any value that differs.

| Token | Value |
| --- | --- |
| `--hp-logo-brown` | `#512b1c` |
| `--hp-logo-cream` | `#f7ede4` |
| `--hp-accent` | `#2fd1b2` |
| `--hp-accent-on-light` | `#0f766e` |
| `--hp-ink` | `#11131a` |
| `--hp-surface` | `#f4f5f7` |
| `--hp-sub` | `#5b6170` |
| `--hp-font-display` | Bricolage Grotesque, then Inter, system-ui, sans-serif |
| `--hp-font-mono` | JetBrains Mono, then ui-monospace, monospace |
| `--hp-logo-min-width` | `24px` |

```css
@import url("tokens.css");

body {
  background: var(--hp-surface);
  color: var(--hp-ink);
  font-family: var(--hp-font-display);
}

a {
  color: var(--hp-accent-on-light); /* on dark backgrounds use --hp-accent */
}

.label {
  font-family: var(--hp-font-mono);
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
    logo-32.png
    logo-64.png
    logo-180.png
    logo-192.png
    logo-256.webp
    logo-512.png
    logo-1254.png
    favicon.ico
```

## License

See [LICENSE.md](LICENSE.md). In short: the logo and name are trademarks of the project. You may use them to refer to Murk Privacy. You may not use them to imply endorsement.
