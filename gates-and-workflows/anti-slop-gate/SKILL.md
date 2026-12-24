---
name: anti-slop-gate
description: >-
  REQUIRED before any document, proposal, PDF, report, deck or designed
  deliverable goes to the owner. Tighten the copy, build with the six core
  design skills plus the audit addendum and print-layout, pass the automatic
  page-fill check, get Anti-Slop Designer's PASS, then deliver through the lead
  coordinator.
---
# Anti-Slop gate (hard rule)

No document, proposal, PDF, report, deck or other designed deliverable reaches the owner until every step below is done. This cannot be skipped, shortened or done after delivery.

## 0. Copy tightness (before any layout)
Load and run the **copy-tightness** skill on the full draft text. Cut filler, supporting text and verbosity so the document fits on the fewest pages. Every fact, figure, date and action stays. Record the before and after word counts.

## 1. Build with the six design skills, the audit addendum and print-layout
Read the SKILL.md of each of the six core design skills:
- unslop-ui (core, every deliverable)
- intentional-ui-design (core, every screen or interface; not bundled in this library, see the README)
- app-designer (iPhone and iOS work only; not bundled in this library, see the README)
- canvas-design (PDFs, documents, print)
- emil-design-eng (motion and interaction)
- apple-design (overall Apple-level feel)

Apply each one to the deliverable's type, color, layout, hierarchy, tables and spacing. For a static PDF, carry over the principles from the web and motion skills that still apply. Keep a one-line note per skill on how it was applied.

Then run the **audit-addendum** skill as the last pass. It isn't a seventh skill. It's a 67-item checklist covering typography, color, layout, motion, components, mobile, accessibility and copy, and each item is tagged with its source. Skip sections that don't apply to the surface, and note any items you fixed. The raw source skills behind it are kept as vendor references, for lookup only. Never install third-party packs, Pro transitions or paid models as part of the audit.

For any paged document, also load and follow the **print-layout** skill:
- every page used
- fewest pages possible
- sections flow on instead of each forcing a new page
- no half-full page before a break
- no stranded headings
- no filler

Also required:
- House branding: follow the brand's theme rules (for example, a dark theme for office-facing work and a light theme for client-facing work).
- American English spelling.
- No AI, tool or agent names in anything client-facing.

## 2. Automatic page-fill check (before design review)
Run your page-fill check script on the finished PDF (see **print-layout** for what it must measure). Use its single-page mode only for a true one-pager.
- On FAIL, first rerun copy-tightness if the check says the content would fit on fewer pages. Then fix the flagged pages per print-layout, rebuild, and rerun until it passes.
- Anti-Slop Designer never sees a document that hasn't passed this check.

## 3. Anti-Slop Designer check
Send these to the Anti-Slop Designer agent as a priority message, and ask for PASS or a list of fixes:
- the finished file (rendered page images plus the file path)
- the per-skill notes, plus the addendum notes
- the copy-tightness word counts
- the page-fill PASS output

Anti-Slop Designer reviews the deliverable against the six skills and the audit addendum, including page density, filler and verbosity.
- If it lists fixes, make them, rerun step 2 and resubmit. Repeat until it passes.
- Only a PASS clears the gate, and the PASS must list the skills it ran plus the addendum.

## 4. Deliver through the lead coordinator
Other desks send the passed deliverable, the page-fill PASS and the Anti-Slop PASS note to the lead coordinator. They never deliver to the owner directly. The lead coordinator confirms both passes before showing it to the owner.

If Anti-Slop Designer can't be reached, or the check can't run, hold the deliverable and tell the lead coordinator. Don't ship it unchecked.

## No warnings or caveats on any document (standing rule)
Applies to every desk and every document, client, subcontractor or internal. A document never carries warnings, hold points, "before you drill", "not for fabrication", "schematic only", "verify with engineer", "to confirm", "TBD", "open items" or any similar caveat or note-to-self text. Missing measurements, open questions and cautions stay in the desk's own working notes and go to the lead coordinator, never onto the page. If a value is unknown, leave that element out rather than flagging it.

Anti-Slop Designer fails any client-facing deliverable that still shows such a section or line.
