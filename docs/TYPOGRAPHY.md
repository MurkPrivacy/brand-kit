# Typography

This page expands the [Typography](../README.md#typography) table in the README. It adds no new fonts and no fixed sizes.

## Roles

| Role | Font | Use it for | Do not use it for |
| --- | --- | --- | --- |
| Display | Newsreader | Headlines, at weight 500 with optical sizing on | Body copy, code, hashes, addresses |
| Body | Bricolage Grotesque | Body copy, buttons, navigation | Code, hashes, addresses |
| Labels | JetBrains Mono | Small uppercase labels, code, numbers in tables, hashes and addresses | Long paragraphs |

## Fallbacks

The fonts are not bundled in this kit. If they fail to load, the fallback stacks in [`tokens.css`](../tokens.css) apply:

- `--murk-font-display`: Newsreader, then ui-serif, Georgia, serif
- `--murk-font-body`: Bricolage Grotesque, then ui-sans-serif, system-ui, sans-serif
- `--murk-font-mono`: JetBrains Mono, then ui-monospace, SFMono-Regular, monospace

Test your layout with the fallbacks on. A page that only looks right with the brand fonts is too fragile.

## Casing

- Headlines and body copy use sentence case, not title case or all capitals.
- Small labels in JetBrains Mono may be uppercase.
- The project name is written **Murk Privacy** in running text. See [Name](../README.md#name).

## Numbers

Use JetBrains Mono for numbers in tables and for any figure that should line up in a column, such as sizes, hashes and versions. Its digits have equal width, so columns stay aligned. Running text keeps the body font.

## Color on text

Pair text and background colors using [COLOR-PAIRINGS.md](COLOR-PAIRINGS.md). Text is silt on murk. Use `--murk-lichen-text` for links and accent text, and `--murk-lichen` for solid fills with murk text.

## Do

- Use the display serif for headlines, the grotesque for body and the mono for labels. That is the whole system.
- Keep line length comfortable for reading, and left-align body copy.
- Use the mono face for anything a reader may copy, such as an address, a hash or a command.

## Do not

- Do not add a fourth font.
- Do not set body copy in the display serif.
- Do not stretch, outline or add shadows to text.
- Do not use all capitals for body copy.
