# Brand

Ink only. A mock has no brand colour, so there is no accent. A dashed outline is the sign for "mock".

| Role | Light files | Dark files |
|---|---|---|
| Loud: mock outline, page outlines, seal, equals sign, tool names | `#111111` | `#fffff5` |
| Mass: the check's fill | `#d9d8cb` | `#2f3742` |
| Muted: connectors, the note under a name | `#666660` | `#9a9a90` |
| Ground, GitHub's, not drawn | `#ffffff` | `#0d1117` |

## Mark

`docs/assets/mark-light.svg` and `mark-dark.svg`, viewBox `0 0 48 64`. Show it at 54 by 72.

- Dashed outline: a page, centre line from 5 to 43 across and 5 to 59 down, corner radius 6, stroke 6. The top right corner is cut 15 in on each side: the fold. Dashed means mock.
- Ten dashes, each drawn as its own stroke: one on each of the three round corners, one on the fold, one on the top, one on the bottom, two on each side. They run from 9.5 to 13 long.
- One solid circle, radius 8.5, centre (21, 43): the seal. It sits low and left of centre. It is the only solid shape, because the hash check is the only real check.
- No letters. One colour. Reads at 32 px.

## Hero

`docs/assets/hero-light.svg` and `hero-dark.svg`. One dashed outline, this mock server, holds three steps on one centre line: draft page, hash check, published page. It grows from the mark: the page with a cut corner, the dashed outline and the seal. Every position below is a stroke centre line.

- Canvas: viewBox `0 0 880 300`. Centre line y 108. Three columns, centres x 170, 440 and 710.
- Strokes: two weights. Thin 2 and heavy 4 in the light file, 1.8 and 3.6 in the dark file. Butt caps, mitre joins.
- Mock: 812 by 162, x 34 to 846, y 27 to 189, corner radius 28. Heavy loud outline, dash 15, gap 10, offset 7.5, path starting at the top centre. The perimeter is 1900, so 76 dashes fit and one sits centred on each corner. It is the only dashed thing.
- Pages: 72 by 100, y 58 to 158, corner radius 12, top right corner cut 28. Thin loud outline, no fill. The left one is the draft.
- Check: a disc, radius 50, mass fill, no outline. Inside it an equals sign: two heavy loud bars, 30 long, at y 101 and 115.
- Seal: a solid loud disc, radius 16, centre (704, 128), on the right page only. It marks the page as published.
- Connectors: one thin muted line in each gap, 144 long, 20 clear of each node, ending in an open chevron head, 7 deep and 14 tall.
- Words: lowercase Satoshi Medium, size 28, outlined to paths. One size. The font is not in this repo. Each is centred under its node. Baseline y 232, loud: draft_report, publish_report, get_report_status. Baseline y 268, muted: sha256 must match, under the check.

## Regenerate

There is no build step. The SVGs were drawn once by a script that is not in this repo, so edit the numbers in the files directly.

- Each light and dark hero shares every path. Only the colours and the two stroke weights differ.
- To change a word, outline the new text in Satoshi Medium (weight 500, tracking -0.04em) and replace the matching `<path>`.
- If the tools in `src/index.js` change, update the three names in the hero and the table in the README.
