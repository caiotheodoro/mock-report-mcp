# Brand

Ink only. A mock has no brand colour, so there is no accent.

| Role | Light files | Dark files |
|---|---|---|
| Ink | `#111111` | `#fffff5` |
| Muted, hero captions only | `#666660` | `#9a9a90` |
| Ground, GitHub's, not drawn | `#ffffff` | `#0d1117` |

## Mark

`docs/assets/mark-light.svg` and `mark-dark.svg`, viewBox `0 0 48 64`. Show it at 54 by 72.

- Dashed outline: a page, centre line from 5 to 43 across and 5 to 59 down, corner radius 6, stroke 6. The top right corner is cut 15 in on each side: the fold. Dashed means mock.
- Ten dashes, each drawn as its own stroke: one on each of the three round corners, one on the fold, one on the top, one on the bottom, two on each side. They run from 9.5 to 13 long.
- One solid circle, radius 8.5, centre (21, 43): the seal. It sits low and left of centre. It is the only solid shape, because the hash check is the only real check.
- No letters. One colour. Reads at 32 px.

## Hero

`docs/assets/hero-light.svg` and `hero-dark.svg`, viewBox `0 0 960 320`. It uses the same primitives: the dashed page, the dash and the seal.

- Left page, no seal: the draft that `draft_report` writes.
- Row of four dashes: the sha256 on its way to the check. Large seal: `publish_report` comparing it with the stored file. Solid bar: the check passed.
- Right page with the seal on it: what `get_report_status` then reads as published. The outline stays dashed because nothing is sent.
- The words are lowercase Satoshi Medium, outlined to paths. The font is not in this repo.

## Regenerate

There is no build step. The four SVGs were generated once by a script that is not in this repo, so edit the numbers in the files directly.

- Keep each light and dark pair identical except for the colours above.
- To change a word, outline the new text in Satoshi Medium (weight 500, tracking -0.04em) and replace the matching `<path>`.
- If the tools in `src/index.js` change, update the three names in the hero and the table in the README.
