# References for writing-for-humans

## Figures

Draw a figure only for the one idea that prose explains badly: an order across 3 or more actors, a before and after change, or a state change. A line of steps is a numbered list. A set of facts is a table. Draw an SVG, never Mermaid, and never the whole system.

1. Write the caption first, as `**Figure N. <takeaway>.**` right under the image. If the caption states no takeaway, draw nothing.
2. If the figure needs more than one paragraph or 5 bullets to explain, split it.
3. Keep the figure small: at most 6 boxes per column, 2 lines per box, 2 clusters, one muted palette.
4. Give the root `<svg>` `role="img"`, a `<title>`, and a `<desc>`. Say the takeaway in the text too.
5. Carry meaning with a shape or a label as well as a color. Use ASCII bytes only.
6. Keep the file next to the doc and embed it as `![alt](file.svg)`. Render it with `qlmanage -t -s 900 -o <dir> <file>.svg`, read the PNG, and fix any overlap.

## Review

The reviewer runs every check and reports PASS or FAIL with findings. A failure starts with the stock reply: "This does not meet our docs standard."

1. Script: `python3 skills/writing-for-humans/scripts/check.py <doc>` exits 0.
2. Point test: read only the first paragraph and write the point in one sentence. Then read the rest. The sentence matches the doc.
3. Task test: do the reader's task (decide, or follow the steps) from the doc alone, and challenge one key assumption.
4. Source test: list 5 random sentences with line numbers and ask the author for each source. A missing source is a FAIL.
5. Thinking test: ask the author for one line on what they decided while writing. No answer is a FAIL.
6. Cut test: name text to cut.

