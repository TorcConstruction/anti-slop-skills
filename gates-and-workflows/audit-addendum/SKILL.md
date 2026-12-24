---
name: audit-addendum
description: >-
  Extra 67-item audit checklist (typography, color, layout, motion, components,
  mobile, accessibility, copy) run as the last pass after the six-skill design
  gate pack. Each item is tagged with the vendor skill it came from.
---
# Anti-Slop Designer audit addendum

Learnings from a November 2026 intake of third-party design skills that are **not already covered** by the six-skill gate pack (`unslop-ui`, `intentional-ui-design`, `app-designer`, `canvas-design`, `emil-design-eng`, `apple-design`) or by the other design skills already in this library.

Use this as an extra pass when reviewing documents, PDFs, apps, and UI. It does not replace the six-skill pack. Skip a section that does not apply to the surface under review.

Each item is tagged with its source. Full skill bodies for the MIT-licensed sources live under `vendor-references/`.

**Not in this addendum (already in the library, or out of scope):** the Emil Kowalski skills vendored earlier (the original 14, including `mobile-native`, `break-ui`, `review-animations`, `pick-ui-library`, `prototype`, `write-swift`); portfolio-only `dxe-hiring-manager-bar`; process skills (`ask-emil`, `learn-taste`, `afk`, `upskill`, `explain-interface`, `build-design`, `variant`); Pro-only transitions or Libraries.dev model files (do not apply or ship those without a plan).

---

## Typography

- [ ] Body measure stays in the 60–75 character range, about `45ch`–`60ch` (roughly 420–570px at 16px). `max-w-prose` (`65ch`) is often too wide. — jakubkrehel/better-typography
- [ ] `text-wrap: pretty` on paragraphs so a lone word does not sit on the last line. `text-wrap: balance` only on headings or short descriptions, never on long paragraphs (Chromium ignores it past six lines). — jakubkrehel/better-typography
- [ ] In running text, use typographic characters: curly quotes (straight quotes stay in code), en dashes in ranges, em dashes for asides, a real ellipsis (`…`), and non-breaking spaces in values such as `10 km`. — jakubkrehel/better-typography
- [ ] `hyphens: auto` only when the element has the correct `lang`. Soft hyphens (`&shy;`) mark optional breaks in long tokens. — jakubkrehel/better-typography
- [ ] `font-variant-numeric: tabular-nums` on timers, counters, prices, and numeric table columns so digits do not shift. Leave figures in prose proportional. Prefer the CSS property over raw `font-feature-settings`. — jakubkrehel/better-typography
- [ ] Below 18px, type is weight 400 or heavier. Light or thin cuts at caption size fail. — jakubkrehel/better-typography
- [ ] Line-height on wrapping body or card copy is generous enough to read (around 1.4–1.5). Do not reuse a display or heading leading (around 1.1) on wrapping text. — jakubkrehel/better-typography
- [ ] A paragraph of three or more lines follows its own script direction (`lang` and `dir` on the paragraph). Short snippets follow the surrounding UI. Digit runs keep LTR order; use `<bdi>` when adjacent RTL text disturbs a value. — jakubkrehel/better-typography
- [ ] Link underlines are a hairline with offset (about 1px thick, 3px offset), not a default tight underline sitting on the glyphs. — jakubkrehel/better-typography

## Color

- [ ] Contrast is measured against the surface the text or icon actually sits on (card, overlay, scrim), not the page background. Check light and dark separately; a passing pair can fail when mirrored. — jakubkrehel/better-colors
- [ ] WCAG 2 AA floors: 4.5:1 for normal text, 3:1 for large text (24px regular or 18.67px bold) and for UI components or graphical objects. Disabled controls and logos are exempt. — jakubkrehel/better-colors
- [ ] If quoting APCA as well: body text at least Lc 75 (prefer 90), labels and headlines Lc 60, large text Lc 45, solid icons and UI Lc 30. Fix failed pairs by changing lightness first, holding hue. Mid-lightness backgrounds (around OKLCH L 0.75) cannot reach body-text contrast even with black; change the background. — jakubkrehel/better-colors
- [ ] Text on images or gradients is checked at the worst region, or given an opaque scrim. Translucent or `backdrop-filter` surfaces are checked against the lightest and darkest content that can scroll behind them. Measure `color-mix()` and opacity modifiers as rendered, not as declared. — jakubkrehel/better-colors
- [ ] One color, one meaning. The accent is not also used as a decorative heading color, and an interactive element is not rendered in a neutral if the accent means “interactive.” Tokens stay in their role (a border token is not reused as text). — jakubkrehel/better-colors
- [ ] One filled or colored primary action per view. Selected tabs or checked segments may use the accent as state, not as a second primary. — jakubkrehel/better-colors
- [ ] Where a dark theme ships, every custom color has a dark variant. `prefers-contrast: more` gets a stronger pair in *each* appearance, not one shared block that darkens a dark theme. — jakubkrehel/better-colors
- [ ] If a hue-to-hue gradient is genuinely required, interpolate in `oklab` (even brightness). Avoid the sRGB gray dead zone. Keep running text off the gradient unless the worst region still passes contrast. (The six-skill pack still forbids decorative hue gradients on app surfaces.) — jakubkrehel/better-colors
- [ ] Gain/loss and other culture-bound status colors are locale tokens, not hardcoded Western red/green, when the product ships to markets that reverse that mapping. — jakubkrehel/better-colors

## Layout and spacing

- [ ] Direction-dependent spacing and inset use logical properties (`margin-inline-start`, `inset-inline-start`, `text-align: start`). Physical `left`/`right` are reserved for geometry such as safe-area insets, with an explicit RTL override. `translateX` and `background-position: left` need an RTL override; they do not flip on their own. — jakubkrehel/better-layout
- [ ] Text containers use `max-width` and `min-height`, not a fixed width or height that will clip a longer translation. Rows wrap. A one-word button label is the highest expansion risk; check with a long-string locale (for example German) or pseudo-localization. — jakubkrehel/better-layout
- [ ] The layout reflows at 320px width and at 200–400% zoom (WCAG 1.4.10) without clipping or overlapping primary content. Tables, maps, and code may scroll inside their own container. Prefer `rem`/`em` breakpoints so a larger browser font size also gets the narrow layout. — jakubkrehel/better-accessibility, jakubkrehel/better-layout
- [ ] Sticky headers and footers set `scroll-padding-block-start` / `scroll-padding-block-end` so focused or anchored targets are not hidden under chrome. Do not also set `scroll-margin` for the same header (the two add up). — jakubkrehel/better-layout, jakubkrehel/better-accessibility
- [ ] Backgrounds and media may bleed to the viewport edge. Controls and text stay inside layout margins and safe areas. `env(safe-area-inset-*)` is zero unless the viewport meta includes `viewport-fit=cover`. — jakubkrehel/better-layout
- [ ] Visual order matches DOM order. Progression that encodes sequence (steps, ratings, progress) mirrors in RTL; the fill starts at the leading edge. — jakubkrehel/better-layout
- [ ] Layouts and components were designed against representative content: long and short names, incomplete records, mixed content types, empty and overflowing values — not uniform placeholders. — kemiljk/dxe-real-content-design
- [ ] A flow that works once is also checked as a repeated daily task: recurring setup, waiting, interruption, context loss, and whether an expert path exists without hiding the first-time path. — kemiljk/dxe-design-for-repetition

## Motion and transitions

- [ ] Animate `transform` and `opacity` by default. Animating `width`, `height`, `top`, or `margin` is a finding unless there is no cheaper equivalent. Never `transition: all`. — emilkowalski/animation-performance
- [ ] Motion is judged on a mid-range phone, not a fast laptop. A 120Hz screen has half the frame budget of 60Hz. Do not call a janky animation “fine” from a desktop recording alone. — emilkowalski/animation-performance
- [ ] `will-change` is a last step for a 1px start/end snap, not the first fix. Animated `blur()` stays under 20px, especially in Safari. Shadows in motion prefer a composited `filter: drop-shadow()` over animating `box-shadow`. — emilkowalski/animation-performance
- [ ] Do not drive a drag or a high-frequency animation through React state or through an inherited CSS variable on a parent. Write `transform` on the moving element (or a motion value). — emilkowalski/animation-performance, emilkowalski/gestures
- [ ] Keyboard-triggered UI (shortcuts, command palettes, focus jumps, arrow-key navigation) has no enter/exit animation. — emilkowalski/remove-animations
- [ ] Motion seen 100+ times a day (core nav, tab switches, in-app route changes, list rows) is removed or reduced until it is not a delay. Fade-in-on-scroll on every section is a finding, including marketing pages. — emilkowalski/remove-animations
- [ ] Functional data (charts, tables, dashboard numbers) does not animate in on every mount or refresh. A number may tick only when its value actually changed from a user action. — emilkowalski/remove-animations
- [ ] Spinners or skeleton shimmers on work that resolves in under 300ms are a finding (they flash as a glitch). Infinite loops (pulse, glow, orb) on persistent decoration are reduced to a single run or removed. — emilkowalski/remove-animations
- [ ] If an animation is deleted, its hidden start state (`opacity: 0`, fill-mode forwards) and any `onAnimationEnd` / unmount delay go with it, or the element stays invisible or the UI waits for motion that is gone. — emilkowalski/remove-animations
- [ ] One entrance per container: if a panel slides in, its children are already there. Do not stagger children of an entering parent. Never stagger high-frequency or keyboard-triggered lists. — emilkowalski/choreograph
- [ ] Uniform stagger (same delay, distance, duration, and easing on every item) is a finding. Product-UI stagger is 30–80ms per item, total under about 300ms; long lists stagger only the first handful. Sequence only when order carries meaning; otherwise move together. Choreography never blocks a control that is already visible. — emilkowalski/choreograph, transitions-polish
- [ ] An exiting item leaves the layout immediately so siblings close the gap while it fades, not after. View swaps in one container crossfade (old exits while new enters). — emilkowalski/choreograph
- [ ] Closes are faster and quieter than opens (for example dropdown/modal open 250ms / close 150ms). Overshoot or bounce belongs on entrances and on the end of a drag, never on a close or a button-triggered dismiss. Never delay a close or a hover-out. — transitions-polish, emilkowalski/gestures
- [ ] Hover-in is quick and direct (≤250ms, ease-out). Hover-out may be softer and slightly longer so it settles instead of snapping. — transitions-polish
- [ ] Translates in product UI stay on a small distance scale (micro 4px, small 6px, base 8px, medium 12px). A translate over about 40px on anything but a full panel or drawer reads sluggish. — transitions-polish
- [ ] Ad-hoc durations and one-off keyframes are flagged when a shared motion token would do the same job. Match the token by *usage* (open, close, hover-out, shake), not by the nearest number. — transitions-dev, transitions-polish
- [ ] Dismiss a drag on distance *or* velocity (about 40–50% of travel, or a short fast flick). Snap-back is fast. Rubber-band at edges rather than a hard stop. — emilkowalski/gestures
- [ ] Reduced motion is opt-in: wrap motion in `@media (prefers-reduced-motion: no-preference)` (or `motion-safe:`). Disable parallax, autoplay, looping decoration, and large-scale travel. Replace slides and zooms with a cross-fade. Keep brief press feedback, loading progress, and instant state changes. — jakubkrehel/better-accessibility
- [ ] Auto-dismiss only for low-stakes confirmations; at least 5 seconds, timer paused on hover or focus. Critical information or the only undo path never lives solely in a timed toast. Looping media has a pause or hide control. — jakubkrehel/better-accessibility
- [ ] Decorative AI-era effects (border beams, thinking orbs, gooey blobs, glowing avatars) appear only where they map to real app state (loading, streaming, listening), one effect per element, with the library’s reduced-motion and light/dark handling left intact. Do not stack two effects on the same control. Do not install or ship Libraries.dev Pro models or Pro transitions in this audit. — libraries-dev

## Components and libraries

- [ ] Native element first: `button` for actions, `a[href]` for navigation, native form controls inside `form`, `details` or a disclosure pattern for show/hide, `dialog`/`popover` for a temporary overlay task. Custom ARIA is additive, not a rewrite of the platform. — kemiljk/dxe-semantic-html-first
- [ ] Prefer a native `<dialog showModal()>` for modal work. A custom overlay has `role="dialog"`, `aria-modal="true"`, an accessible name, `inert` on everything behind it (overlay rendered outside that tree), Escape to close, and focus returned to the trigger. — jakubkrehel/better-accessibility, kemiljk/dxe-semantic-html-first
- [ ] The interaction’s contract is explicit: what triggers it, which states persist, what happens if it is interrupted, how it recovers, and how you would accept it. Unresolved behavior in a mockup or component is a finding. — kemiljk/dxe-interaction-contracts
- [ ] Before adding a new component or pattern, decide reuse, a variant, an API change, or a new pattern, and name the compatibility cost. One-off restyles of an existing system component are a finding. — kemiljk/dxe-design-system-evolution
- [ ] Prefer native CSS and HTML over legacy workarounds when support is acceptable (progressive enhancement). Do not polyfill a feature the target browsers already have, and do not use an unsupported feature as the only path. — kemiljk/dxe-modern-css-html
- [ ] A control’s appearance matches its behavior. Hidden actions, icon-only controls without a visible or accessible name, and cues that suggest a different action are findings. — kemiljk/dxe-interface-affordances
- [ ] Happy-path prototypes headed for production are checked for empty, error, disabled, loading, offline, and permission-denied states, plus obvious security boundaries (what is shown to whom). — kemiljk/dxe-prototype-to-production, jakubkrehel/state-machine
- [ ] Delight is useful feedback and anticipation, not novelty on top of a broken or untrusted flow. Function and trust come before belonging, competence, or growth. A proposed addition that has no concrete user need is cut. — kemiljk/dxe-product-delight, kemiljk/dxe-software-needs-hierarchy, kemiljk/dxe-subtractive-design
- [ ] Android surfaces, when present, follow Material target sizes (48×48dp), platform controls, and adaptive layout rather than a transplanted iOS or web pattern. — kemiljk/dxe-android-native-ui

## Mobile

- [ ] Hit targets meet at least WCAG 2.5.8 (24×24px, with the spacing exception) and, on iPhone work, Apple’s 44×44pt. Material is 48×48dp. The visible glyph may stay small; expand the hit area on the `<label>` or `<button>` (not the `<input>`), and shrink it if it collides with another control. — jakubkrehel/better-accessibility
- [ ] Decorative overlays (scrims, glows, full-bleed `::after`) that are not themselves controls have `pointer-events: none`, or they swallow clicks on the control underneath. — jakubkrehel/better-accessibility
- [ ] Every drag, swipe, pinch, or path gesture has a single-pointer alternative (WCAG 2.5.1 / 2.5.7), such as move buttons or a menu. `touch-action: none` is scoped to the custom-gesture surface, not the whole page. — jakubkrehel/better-accessibility, emilkowalski/gestures

## Accessibility

- [ ] `:focus-visible` is visible. `outline: none` without a checked replacement is a fail. Prefer keeping the browser ring with `outline-offset: 2px`. A custom ring is checked against every adjacent surface, including hover and selected states, and holds up in `forced-colors`. — jakubkrehel/better-accessibility
- [ ] Pages with repeated chrome have a skip link to `main`. In-page targets are not hidden under sticky chrome (see scroll-padding above). — jakubkrehel/better-accessibility
- [ ] No positive `tabindex`. `tabindex="0"` only on custom controls that are not natively focusable; `tabindex="-1"` for programmatic focus. Composite widgets (tabs, menus, toolbars, radio groups) use a single Tab stop and roving tabindex or `aria-activedescendant`. — jakubkrehel/better-accessibility
- [ ] Every form control has a visible label (not placeholder-as-label). Errors are associated with the field and say how to fix them. Groups of related controls use `fieldset`/`legend` where that is the native pattern. — jakubkrehel/better-accessibility, jakubkrehel/better-writing
- [ ] Decorative images and icons are `alt=""` or `aria-hidden="true"`. Meaningful graphics have a short text alternative. The screen-reader name matches the visible label. — jakubkrehel/better-accessibility
- [ ] The document or root has a `lang`. — jakubkrehel/better-accessibility, jakubkrehel/better-typography

## Copy

- [ ] Status and error copy names the problem and the next step, in the product’s voice, not a generic “Something went wrong.” Empty states say what to do next. — jakubkrehel/better-writing
- [ ] Destructive confirmations name the object and the consequence. High-stakes deletes require typing the name (or an equivalent explicit confirm) and stay disabled until it matches. — jakubkrehel/better-writing
- [ ] Plurals, counts, and locale-sensitive formats (dates, currency) are real locale strings, not English concatenated with a number. Placeholder text is an example, never the only label. — jakubkrehel/better-writing

---

## How to apply

1. Run the six-skill gate pack first.
2. Run this addendum on the same surface; skip sections that do not apply (for example, skip Android if there is no Android UI; skip Libraries.dev items if there are no decorative effects).
3. Report only concrete findings, with the source tag above. Do not install third-party skill packs, Pro recipes, or paid models as part of the audit.
4. Transitions.dev snippets may be used inside your own products under that project’s license, but the collection must not be republished as a competing motion pack.

## Intake sources and licenses

| Source | What was downloaded | License |
| --- | --- | --- |
| https://aiforui.dev/skills | Catalog only (Nov 15, 2026 page). Skill bodies are the Emil Kowalski repo. | Catalog page; skills are MIT (Emil Kowalski, 2026) |
| https://github.com/emilkowalski/skills | 20 skills | MIT |
| https://www.designengineer.xyz/skills | Catalog page. Bodies from https://github.com/kemiljk/skills (21 skills) | MIT (Karl Koch, 2026) |
| https://transitions.dev/skill.html | `transitions-dev`, `transitions-polish`, `transitions-ui-generation` | Transitions.dev License: free use in products; no redistributing the library as a competing pack. Tooling is MIT. Pro transitions need a plan (Business if a company pays). |
| https://libraries.dev/skill | `libraries-dev` skill | Package source is MIT (Jakub Antalik, 2026). Bundled ML models are under a separate model license and need a plan for commercial release. |
| https://github.com/jakubkrehel/skills | 16 skills | MIT (Jakub Krehel, 2026) |
