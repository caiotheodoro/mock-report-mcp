# Brand

Ink only. A mock has no brand colour, so there is no accent. A dashed outline is the sign for "mock".

| Role | Light files | Dark files |
|---|---|---|
| Loud: mock outline, page outlines, seal, equals sign, the word under it | `#111111` | `#fffff5` |
| Mass, second step: the two hash chips | `#d9d8cb` | `#2f3742` |
| Muted: connectors, the hash placeholders, the two state names | `#666660` | `#9a9a90` |
| Ground, GitHub's, not drawn | `#ffffff` | `#0d1117` |

## Mark

`docs/assets/mark-light.svg` and `mark-dark.svg`, viewBox `0 0 48 64`. Show it at 54 by 72.

- Dashed outline: a page, centre line from 5 to 43 across and 5 to 59 down, corner radius 6, stroke 6. The top right corner is cut 15 in on each side: the fold. Dashed means mock.
- Ten dashes, each drawn as its own stroke: one on each of the three round corners, one on the fold, one on the top, one on the bottom, two on each side. They run from 9.5 to 13 long.
- One solid circle, radius 8.5, centre (21, 43): the seal. It sits low and left of centre. It is the only solid shape, because the hash check is the only real check.
- No letters. One colour. Reads at 32 px.

## Hero

`docs/assets/hero-light.svg` and `hero-dark.svg`. One dashed outline, this mock server, holds one row on centre line y 108: draft page, its sha256, an equals sign, the sha256 that `publish_report` is called with, published page. The `=` sits between the two hashes, not between the pages. It grows from the mark: the page with a cut corner, the dashed outline and the seal. Positions are stroke centre lines.

- Canvas: viewBox `0 0 880 264`, symmetric about x 440. Strokes: thin 2 and heavy 4 light, 1.8 and 3.6 dark. Butt caps, mitre joins.
- Mock: 812 by 162, x 34 to 846, y 27 to 189, corner radius 28. Heavy loud outline, dash 15, gap 10, offset 7.5, from the top centre; 76 dashes, one centred on each corner. The only dashed thing.
- Pages: 72 by 100, y 58 to 158, x 84 and 724, corner radius 12, top right cut 28. Thin loud outline, no fill. Seal: solid loud disc, radius 16, centre (754, 128), right page only.
- Hash chips: two pills 158.28 by 44, radius 22, mass second step, no outline, 20 clear of the equals sign. Each holds the muted placeholder `<sha256>`, the README's notation for a value.
- Equals sign: two heavy loud bars, x 425 to 455, at y 101 and 115.
- Connectors: thin muted lines page to chip and chip to page, 20 clear of each end, open chevron head 7 deep and 14 tall.
- Words: lowercase Satoshi Medium, size 28, outlined to paths, one size. Baseline y 232: draft (muted) under the left page, must match (loud) under the equals sign, published (muted) under the right page.

## Regenerate

There is no build step. The SVGs were drawn once by a script that is not in this repo, so edit the numbers in the files directly.

- Each light and dark hero shares every path. Only the colours and the two stroke weights differ.
- To change a word, outline the new text in Satoshi Medium (weight 500, tracking -0.04em) and replace the matching `<path>`.
- If the tools in `src/index.js` change, update the hero's title and alt, and the table in the README.
