# AIconic brand icon design review

## Research basis

The `svg-design` skill by `tryopendata/skills` was the most-installed relevant SVG design skill found on skills.sh during this review (the listing showed 377 installs). Its core guidance is to treat SVG as code: keep it minimal and meaningful, use a 24×24 canvas by default, and use consistent, simple geometry. Its [icon-design reference](https://github.com/tryopendata/skills/blob/main/plugins/opendesign/skills/svg-design/references/icon-design.md) adds pixel-grid alignment and optical balance.

Visual references are principles, not templates: [OpenAI's brand guidance](https://openai.com/brand/) explicitly asks products to maintain distinct identities; [Apple's app icon guidance](https://developer.apple.com/design/human-interface-guidelines/app-icons/) emphasizes one simple, distinctive idea that survives small sizes. The icon uses neither those brands' marks nor Claude's starburst; it focuses on AIconic's own output: a set of designed icons.

SVG structure was cross-checked against the [skills.sh icon-design reference](https://github.com/tryopendata/skills/blob/main/plugins/opendesign/skills/svg-design/references/icon-design.md) and [WCAG 2.2 SC 1.4.11](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html) (3:1 contrast for meaningful graphical objects).

## Iteration review

| Direction | Read at small sizes | Product signal | Result |
| --- | --- | --- | --- |
| Previous sun/ring | Thin details | No clear link to icon creation | Replaced |
| A + sparkle pass | Legible | Generic AI/monogram; didn't show what the product makes | Rejected after visual review |
| One glyph, four treatments | 2×2 icon tiles remain distinct at favicon sizes | A shared motif shown as outline, filled, split-tone, and layered treatments represents the product's icon-style variations | Current direction |

The 2×2 layout borrows the familiar app-icon tile language of app marketplaces, while the repeated diamond motif shows one idea becoming multiple visual treatments. It avoids text, a literal AI label, and a generic sparkle so the image still tells the product story on its own.

This is a qualitative design review, not a user study or a claim that the mark matches the cited brands. SVG rasters were inspected at 16, 32, and 64 pixels; both SVG entry points contain identical artwork.
