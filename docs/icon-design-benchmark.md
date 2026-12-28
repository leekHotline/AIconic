# AIconic brand icon benchmark

## Research basis

The `svg-design` skill by `tryopendata/skills` was the most-installed relevant SVG design skill found on skills.sh during this review (the listing showed 377 installs). Its core guidance is to treat SVG as code: keep it minimal and meaningful, use a 24×24 canvas by default, and use consistent, simple geometry. Its [icon-design reference](https://github.com/tryopendata/skills/blob/main/plugins/opendesign/skills/svg-design/references/icon-design.md) adds pixel-grid alignment and optical balance.

The implementation was cross-checked against the [Lucide icon specification](https://lucide.dev/contribute/icons/specification) (24×24 canvas, consistent 2px centered strokes, rounded caps/joins) and [WCAG 2.2 SC 1.4.11](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html) (3:1 contrast for meaningful graphical objects).

## Before/after benchmark

Scores use a small static rubric: 0 = misses, 1 = partial, 2 = meets. This is a design/markup audit, not a user study or automated perception benchmark.

| Criterion | Previous sun/ring SVG | New A + sparkle SVG | Check |
| --- | ---: | ---: | --- |
| 24×24 canvas and clear safe area | 0 | 2 | New mark uses a 24×24 viewBox; visible geometry stays at least 1 unit from the edge. |
| Consistent, small-size geometry | 0 | 2 | The old 3.2-unit stroke on an 80-unit canvas scales to 0.64px at 16px; the new 2-unit stroke on a 24-unit canvas scales to 1.33px, with round caps and joins. |
| Meaningful-shape contrast | 2 | 2 | The old `#1A1A2E` stroke on white passes; new white against the gradient endpoints is 7.90:1 (`#4338CA`) and 5.70:1 (`#7C3AED`). |
| AIconic brand recognition | 0 | 2 | The previous ring had no clear relationship to the AIconic name; the replacement pairs an A monogram with a creative spark. |
| SVG rendering simplicity | 0 | 2 | Removes both drop-shadow filters, opacity effects, and nested transforms; the new mark uses a gradient, one path, and one sparkle path. |
| **Total** | **2/10** | **10/10** | Heuristic score; Chrome renders at 16, 32, and 64 CSS pixels all retained visible glyph pixels. |

Both `src/app/icon.svg` (browser/app icon) and `public/icon_rename.svg` (workspace header) use the same artwork so the app has a consistent mark across entry points.
