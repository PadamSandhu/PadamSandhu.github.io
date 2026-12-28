# Why AI Coding Agents Break Real UIs (And How to Benchmark)

Canonical HTML: https://padamjitsandhu.com/videos/ai-ui-benchmark-screenshot-to-code/
YouTube: https://youtu.be/eT0I7wDe-lI
Duration: 4:07
Author: Padamjit (Padam) Sandhu
Primary reference: IEEE ICCCES 2026: A Review of Screenshot-to-Code Generation Systems (https://doi.org/10.1109/iccces62661.2026.11436626)

Padamjit (Padam) Sandhu describes some failures of current Figma to React code generation from screenshots, the limitations of using SSIM as a measure of success, and other ways to assess the quality of the generated UI.

There are many deficiencies in the UI produced by applying various vision-based models to a screenshot of a design, which simple measures of pixel correspondence will not detect. These include hard-coded widths, incorrect and incomplete tab sequences, lack of appropriate ARIA attributes and values, and colors differing from the design. Padamjit describes a range of tests to apply along 4 dimensions, running in a Render-Inspect-Repair cycle, all headless, including Axe tests for accessibility, and checking correspondence to design tokens. He advocates at least 3 sets of tests to pass in CI. Based on material in his IEEE ICCCES 2026 paper. Opinions are those of the author, not PayPal.

## Chapters
- 0:00 The movie-set storefront illusion
- 0:28 Why fast Figma-to-React code breaks on resize
- 0:51 Why pixel overlap and SSIM benchmarks mislead teams
- 1:18 Four recurring defects in AI UI generation
- 1:49 The 4-axis UI evaluation rubric
- 2:22 Why one-shot image-to-JSX leaves models flying blind
- 2:42 The closed Render-Inspect-Repair browser loop
- 3:08 Grounding UI generation in live design tokens
- 3:22 Three CI gates before merging AI-generated UI
- 3:43 Building real framing behind the paint
