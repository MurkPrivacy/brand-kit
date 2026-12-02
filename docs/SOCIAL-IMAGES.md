# Social images

Sizes and layout rules for images posted to social profiles and repositories. This page applies the rules in the [README](../README.md#usage), [colors](COLOR-PAIRINGS.md) and [typography](TYPOGRAPHY.md) to common formats. It adds no new brand rules.

## Sizes

| Use | Size in pixels | Ratio | File to start from |
| --- | --- | --- | --- |
| X profile image | 400 x 400 | 1:1 | `logo/murk-avatar-400.png` |
| X header | 1500 x 500 | 3:1 | `logo/murk-mark-512.png` on murk |
| X post image | 1600 x 900 | 16:9 | `logo/murk-mark-512.png` on murk |
| GitHub social preview | 1280 x 640 | 2:1 | `social/og.png`, extended to 1280 x 640 |
| GitHub organization or user avatar | 500 x 500 | 1:1 | `logo/murk-tile-1024.png` |

## Ready-made card

`social/og.png` is the link preview card, 1200 x 630 (about 1.91:1), the size used by Open Graph and X link cards. Use it as it is, or as the reference for layout.

Export at the listed size. Do not let the platform upscale a smaller file.

## Layout

- One message per image. A headline and at most one short supporting line.
- The headline is the largest element. It should be readable on a phone without opening the image.
- Keep text and the mark out of the outer 8% of every edge. Platforms crop and round corners differently.
- On the X header, keep the left third clear of text. The profile image covers part of it on most screens.
- Use murk `#0d120f` or deep `#080b09` as the background, with silt text and the silt mark. Flat color reads better at small sizes than gradients or textures. Lichen is for one highlight at most.

### Safe area in pixels

The outer 8% of each edge, rounded up to a whole pixel, for each size in the table above.

| Use | Left and right | Top and bottom |
| --- | --- | --- |
| X profile image | 32px | 32px |
| X header | 120px | 40px |
| X post image | 128px | 72px |
| GitHub social preview | 103px | 52px |
| GitHub organization or user avatar | 40px | 40px |

On the X header, the left third is 500px wide. Keep text out of it as well.

## Text

- Use the approved name "Murk Privacy", two words, as set out in the [README](../README.md#name).
- Do not put prices, yields or dates on an image. They go stale and cannot be edited after posting.
- Status words follow the README: pre-launch, spec stage. Do not describe anything as live that is not.

## Before you post

Run through the [before you publish](../README.md#before-you-publish) checklist. Check the image once at full size and once at the size it shows in a feed.
