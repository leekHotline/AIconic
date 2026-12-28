# AIconic brand icon design review

## Research basis

The `svg-design` skill by `tryopendata/skills` was the most-installed relevant SVG design skill found on skills.sh during this review (the listing showed 377 installs). Its core guidance is to treat SVG as code: keep it minimal and meaningful, use a 24×24 canvas by default, and use consistent, simple geometry. Its [icon-design reference](https://github.com/tryopendata/skills/blob/main/plugins/opendesign/skills/svg-design/references/icon-design.md) adds pixel-grid alignment and optical balance.

Visual references are principles, not templates: [OpenAI's brand guidance](https://openai.com/brand/) explicitly asks products to maintain distinct identities; [Apple's app icon guidance](https://developer.apple.com/design/human-interface-guidelines/app-icons/) emphasizes one simple, distinctive idea that survives small sizes. Claude's restrained editorial character is a tonal reference; its terracotta palette and starburst mark are intentionally not reused. The result uses an original A silhouette, cool porcelain/ink palette, and a single indigo point integrated into the letter's counter.

SVG structure was cross-checked against the [skills.sh icon-design reference](https://github.com/tryopendata/skills/blob/main/plugins/opendesign/skills/svg-design/references/icon-design.md) and [WCAG 2.2 SC 1.4.11](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html) (3:1 contrast for meaningful graphical objects).

## Iteration review

| Direction | Read at small sizes | Originality | Brand fit | Result |
| --- | --- | --- | --- | --- |
| Previous sun/ring | Thin details | Generic | No AIconic cue | Replaced |
| First A + sparkle pass | Legible | Generic gradient and sparkle | Literal monogram | Rejected after visual review |
| AIconic: ink monogram + indigo point | Bold silhouette | Custom letterform with accent integrated into its counter | Creative tool, calm and precise | Current direction |

This is a qualitative design review, not a user study or a claim that the mark matches the cited brands. SVG rasters were inspected at 16, 32, and 64 pixels; both SVG entry points contain identical artwork.
