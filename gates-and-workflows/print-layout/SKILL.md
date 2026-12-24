---
name: print-layout
description: >-
  REQUIRED when building any PDF, proposal, report or other paged document:
  rules for full pages, fewest pages, page-break flow and no filler copy, plus
  the automatic page-fill check that must pass before design review.
---
# Print layout: full pages, fewest pages

A paged document should read as dense and deliberate. Empty space belongs inside the layout, as margins and gutters. It should never be a half-empty page.

## Rules
1. **Every page is used.** No non-final page may be mostly empty. Target at least 70% vertical fill inside the margins on every page except the last.
2. **Fewest pages possible.** If the content fits in fewer pages, use fewer. Tighten spacing, merge short sections, or move a small table beside text before you add a page.
3. **Sections flow.** Never force a page break before each section (`break-before: page`). A new section starts on the current page when at least about a quarter of the page is left. Only the cover, or a true appendix, may force a fresh page.
4. **No half-full page before a break.** If a forced break would leave a page under 70% full, remove the break or pull the next content up.
5. **No stranded headings.** A heading always keeps at least its first two or three lines or table rows with it (`break-after: avoid`, `break-inside: avoid` on heading plus first block, `orphans: 3; widows: 3`).
6. **Tables:** keep rows together (`tr { break-inside: avoid }`), repeat the header row on continued pages, and never leave a single row alone on a page.
7. **The last page** may be short, but not under about 40%. If it is, pull content up or rebalance.
8. **No verbosity or filler.** Cut intros that restate the title, generic transitions, repeated summaries and padding sentences. Every sentence must carry a fact, a number, a decision or an action. Shorter copy is how a page gets fuller, not looser spacing.
9. **Spacing scale:** use one compact rhythm (for example 4, 8, 12, 16, 24 pt). No section gap over about 24 pt. Don't use oversized hero blocks on inner pages.
10. **Fill with substance, not decoration.** Never fill a gap with a stock graphic, a pull quote or extra whitespace. Rebalance real content instead.

## Automatic page-fill check (must pass)
Run a page-fill check script on the finished PDF before it goes to design review. This library doesn't bundle one; point this step at your own, for example:

`python3 <your-tools>/page_fill_check.py "<file.pdf>"`

- It should render every page, measure how much is used, and flag sparse pages, large empty blocks, a too-short last page, likely stranded headings, and whether the content would fit in fewer pages.
- Exit 0 means PASS. Exit 1 means FAIL: fix the flagged pages under the rules above, rebuild, and run it again until it passes.
- Use a single-page mode (for example `--single-page`) only for a true one-page deliverable.
- Include the PASS output when submitting for design review.

## No warnings or caveats on any document (standing rule)
Applies to every desk and every document, client, subcontractor or internal. A document never carries warnings, hold points, "before you drill", "not for fabrication", "schematic only", "verify with engineer", "to confirm", "TBD", "open items" or any similar caveat or note-to-self text. Missing measurements, open questions and cautions stay in the desk's own working notes and go to the lead coordinator, never onto the page. If a value is unknown, leave that element out rather than flagging it.
