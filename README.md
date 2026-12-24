# Anti-Slop Skills

A library of agent skills that make software, PDFs and product assets look deliberately designed instead of AI-generated. Each skill is a folder with a `SKILL.md` (plus any references, scripts, fonts and assets it needs) that works in Grok Bot, Cursor and Claude Code.

**57 skills in 4 lanes.**

| Lane | Skills | What it is for |
| --- | ---: | --- |
| [`gates-and-workflows/`](#1-gates-and-workflows-6) | 6 | The review gate and the process rules around it |
| [`ui-and-layout/`](#2-ui-and-layout-15) | 15 | The core design skills for screens, motion and visual work |
| [`copy-and-content/`](#3-copy-and-content-4) | 4 | Tight copy and real content before layout |
| [`vendor-references/`](#4-vendor-references-32) | 32 | Third-party skills kept for lookup, grouped by author |

## Why vendor references sit in their own lane

The first three lanes are the core set: the skills an agent should load by default. The vendor lane holds the rest of three third-party packs. They are good, but many overlap the core set (several motion skills, several review skills), and an agent that loads all of them at once gets competing instructions and a crowded skill list. Keeping them in a separate lookup lane means the core set stays small and decisive, and the vendor skills are still one copy away when a job needs a specialist, such as an accessibility pass or native Android UI.

## Quick start

Copy the skill folders you want into your tool's skills directory. Keep each folder whole and keep its name; the folder name is the skill's slug.

```bash
git clone <this-repo-url> anti-slop-skills
cd anti-slop-skills

# Cursor (all projects)
mkdir -p ~/.cursor/skills
cp -R gates-and-workflows/* ui-and-layout/* copy-and-content/* ~/.cursor/skills/

# Claude Code (one project; use ~/.claude/skills/ for all projects)
mkdir -p .claude/skills
cp -R gates-and-workflows/* ui-and-layout/* copy-and-content/* .claude/skills/
```

- **Grok Bot:** import the same folders into the bot's skills library, then run `anti-slop-designer-getting-started` as the first conversation so the bot learns your brands, repos and review rules.
- **Start with the three core lanes.** Add a vendor skill only when a job calls for it: `cp -R vendor-references/jakubkrehel/better-accessibility ~/.cursor/skills/`.
- **Make the gate yours.** `document-formatting` is a worked example of one house style, so swap in your own colors, fonts and license line. `print-layout` and `anti-slop-gate` expect a page-fill check script that you supply.

## 1. Gates and workflows (6)

| Skill | What it does |
| --- | --- |
| [anti-slop-gate](gates-and-workflows/anti-slop-gate/SKILL.md) | The hard gate every deliverable passes before it ships: tight copy, the design skills, a page-fill check, then a PASS. |
| [anti-slop-designer-getting-started](gates-and-workflows/anti-slop-designer-getting-started/SKILL.md) | First conversation for a new Anti-Slop Designer bot: learns your brands, repos and review rules, then saves them. |
| [design-cloud-agent-launch](gates-and-workflows/design-cloud-agent-launch/SKILL.md) | When to hand design work to a Cursor Cloud Agent, and how to pick and verify its model. |
| [audit-addendum](gates-and-workflows/audit-addendum/SKILL.md) | A 67-item last-pass checklist distilled from the vendor skills, each item tagged with its source. |
| [print-layout](gates-and-workflows/print-layout/SKILL.md) | Rules for paged documents: full pages, fewest pages, clean page breaks and no stranded headings. |
| [document-formatting](gates-and-workflows/document-formatting/SKILL.md) | House formatting rules for proposals and contracts: margins, type, color, tables and signature blocks. |

## 2. UI and layout (15)

| Skill | What it does |
| --- | --- |
| [unslop-ui](ui-and-layout/unslop-ui/SKILL.md) | Turns AI-looking UI into a designed interface with its own character, fixing spacing, color, type and layout in order. |
| [apple-design](ui-and-layout/apple-design/SKILL.md) | Apple's approach to interface design and fluid, physical motion, translated for the web. |
| [emil-design-eng](ui-and-layout/emil-design-eng/SKILL.md) | Emil Kowalski's rules for UI polish, component design and the small details that make software feel great. |
| [canvas-design](ui-and-layout/canvas-design/SKILL.md) | Creates original static visual work (posters, PDFs, art) from a stated design philosophy. Bundles its fonts. |
| [mobile-native](ui-and-layout/mobile-native/SKILL.md) | Makes a web app feel native on a phone: hover states, tap flashes, the 100vh bug, input zoom and safe areas. |
| [pick-ui-library](ui-and-layout/pick-ui-library/SKILL.md) | Picks the right frontend library for a task from a curated, opinionated list. |
| [prototype](ui-and-layout/prototype/SKILL.md) | Builds several genuinely different versions of a UI piece behind a live picker. |
| [break-ui](ui-and-layout/break-ui/SKILL.md) | Stress-tests a UI with worst-case data: long names, empty lists, huge counts and non-Latin text. |
| [ask-sonner](ui-and-layout/ask-sonner/SKILL.md) | Guide to the Sonner toast library: setup, styling, recipes and common fixes. |
| [animate](ui-and-layout/animate/SKILL.md) | Builds a web animation from scratch, making each decision in the order that makes it feel right. |
| [animate-expo](ui-and-layout/animate-expo/SKILL.md) | The same bar for React Native and Expo: gestures, sheets, haptics and motion off the JS thread. |
| [animation-vocabulary](ui-and-layout/animation-vocabulary/SKILL.md) | Glossary that turns a vague description of a motion effect into its exact term. |
| [find-animation-opportunities](ui-and-layout/find-animation-opportunities/SKILL.md) | Finds places that should animate and rejects those that shouldn't. Read-only. |
| [improve-animations](ui-and-layout/improve-animations/SKILL.md) | Audits a codebase's motion code and writes prioritized plans other agents can execute. |
| [review-animations](ui-and-layout/review-animations/SKILL.md) | Strict review of animation code against a high craft bar. |

Two skills that the gate names are **not bundled here**, because their authors published them without a license that allows redistribution:

- **app-designer** (iPhone and iOS app design) by Tobia Donadon. It is free from the [author's page](https://www.tobiadonadon.com/projects/construct/material/skills/app-designer).
- **intentional-ui-design** (authored, product-specific interfaces). Not publicly licensed, so it is left out.

The gate works without them; add your own copies beside the other skills if you have them.

## 3. Copy and content (4)

| Skill | What it does |
| --- | --- |
| [copy-tightness](copy-and-content/copy-tightness/SKILL.md) | Trims filler and verbosity before layout so a document fits the fewest pages without losing a fact. |
| [better-writing](copy-and-content/better-writing/SKILL.md) | Writes and reviews interface copy: labels, errors, empty states and confirmations. |
| [dxe-write-first-design](copy-and-content/dxe-write-first-design/SKILL.md) | Settles uncertain product decisions in a short written brief before design or build work. |
| [dxe-real-content-design](copy-and-content/dxe-real-content-design/SKILL.md) | Shapes interface structure with representative content instead of placeholders. |

## 4. Vendor references (32)

### Emil Kowalski (5)

| Skill | What it does |
| --- | --- |
| [animation-performance](vendor-references/emilkowalski/animation-performance/SKILL.md) | Keeps web animations inside the frame budget and finds the cause of dropped frames. |
| [choreograph](vendor-references/emilkowalski/choreograph/SKILL.md) | Coordinates several animating elements so a group reads as one intentional motion. |
| [gestures](vendor-references/emilkowalski/gestures/SKILL.md) | Builds drag, swipe and sheet interactions that track the finger and stay interruptible. |
| [remove-animations](vendor-references/emilkowalski/remove-animations/SKILL.md) | Finds animations an interface doesn't need and removes them cleanly. |
| [write-swift](vendor-references/emilkowalski/write-swift/SKILL.md) | Modern Swift: value types, Swift 6 concurrency, generics, performance and Swift Testing. |

### Karl Koch, `kemiljk` (18)

| Skill | What it does |
| --- | --- |
| [dxe](vendor-references/kemiljk/dxe/SKILL.md) | Broad design-engineering review of a repository or UI surface; the entry point to the set. |
| [dxe-ai-output-judgement](vendor-references/kemiljk/dxe-ai-output-judgement/SKILL.md) | Critiques generated UI, copy or code for quality. |
| [dxe-android-native-ui](vendor-references/kemiljk/dxe-android-native-ui/SKILL.md) | Builds or reviews Android interfaces in Compose or Views. |
| [dxe-apple-native-ui](vendor-references/kemiljk/dxe-apple-native-ui/SKILL.md) | Builds or reviews native Apple interfaces, including macOS window behavior. |
| [dxe-design-engineering](vendor-references/kemiljk/dxe-design-engineering/SKILL.md) | Translates design intent into production components. |
| [dxe-design-for-repetition](vendor-references/kemiljk/dxe-design-for-repetition/SKILL.md) | Improves workflows that are used again and again, where small frictions add up. |
| [dxe-design-system-evolution](vendor-references/kemiljk/dxe-design-system-evolution/SKILL.md) | Decides whether to reuse a component, add a variant, change an API or add a pattern. |
| [dxe-fluid-design](vendor-references/kemiljk/dxe-fluid-design/SKILL.md) | Designs springs, gestures and interruptible motion where physical continuity matters. |
| [dxe-humane-functionalism](vendor-references/kemiljk/dxe-humane-functionalism/SKILL.md) | A Danish-functionalist design pass grounded in actual use. |
| [dxe-intentional-craft](vendor-references/kemiljk/dxe-intentional-craft/SKILL.md) | Connects a human outcome to focused scope, implementation choices and evidence of craft. |
| [dxe-interaction-contracts](vendor-references/kemiljk/dxe-interaction-contracts/SKILL.md) | Defines the behavior an interaction promises: triggers, states, interruption and recovery. |
| [dxe-interface-affordances](vendor-references/kemiljk/dxe-interface-affordances/SKILL.md) | Fixes unclear interaction cues, hidden actions and weak hit targets. |
| [dxe-modern-css-html](vendor-references/kemiljk/dxe-modern-css-html/SKILL.md) | Chooses native CSS and HTML features over legacy workarounds, with browser support in mind. |
| [dxe-product-delight](vendor-references/kemiljk/dxe-product-delight/SKILL.md) | Adds care, anticipation and useful feedback when polish is the goal. |
| [dxe-prototype-to-production](vendor-references/kemiljk/dxe-prototype-to-production/SKILL.md) | Hardens a prototype for real use: failure states, accessibility, security and upkeep. |
| [dxe-semantic-html-first](vendor-references/kemiljk/dxe-semantic-html-first/SKILL.md) | Chooses HTML semantics and accessible behavior for controls and forms. |
| [dxe-software-needs-hierarchy](vendor-references/kemiljk/dxe-software-needs-hierarchy/SKILL.md) | Reviews software against a hierarchy of user needs, from basic function up to growth. |
| [dxe-subtractive-design](vendor-references/kemiljk/dxe-subtractive-design/SKILL.md) | Simplifies noisy interfaces and tests whether a proposed addition serves a real need. |

### Jakub Krehel (9)

| Skill | What it does |
| --- | --- |
| [better-accessibility](vendor-references/jakubkrehel/better-accessibility/SKILL.md) | Reviews and fixes keyboard, focus, ARIA, forms and announcements against WCAG 2.2. |
| [better-colors](vendor-references/jakubkrehel/better-colors/SKILL.md) | Builds and checks color systems: palettes, semantic tokens, formats and contrast. |
| [better-interface](vendor-references/jakubkrehel/better-interface/SKILL.md) | Reviews a screen or flow across every dimension and returns one ranked report. |
| [better-layout](vendor-references/jakubkrehel/better-layout/SKILL.md) | Sets grouping, alignment and responsive structure so a layout survives resizing and translation. |
| [better-motion](vendor-references/jakubkrehel/better-motion/SKILL.md) | Decides what should animate and builds it with exact durations, easings and distances. |
| [better-typography](vendor-references/jakubkrehel/better-typography/SKILL.md) | Sets and reviews the type scale, spacing, font features, wrapping and punctuation. |
| [better-ui](vendor-references/jakubkrehel/better-ui/SKILL.md) | Polishes surfaces and icons with exact values for radius, optical alignment and shadows. |
| [interface-review](vendor-references/jakubkrehel/interface-review/SKILL.md) | Reviews a branch or pull request for the interface problems it introduced. |
| [state-machine](vendor-references/jakubkrehel/state-machine/SKILL.md) | Renders every state of a component on a throwaway page with a switcher. |

## Attribution and licensing

The gate and workflow skills, `copy-tightness` and `audit-addendum` are original to this library. Everything else is third-party work, included unmodified under its own license:

| Source | Skills here | License |
| --- | --- | --- |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) by Emil Kowalski | 13 in `ui-and-layout/`, 5 in `vendor-references/emilkowalski/` | MIT: [license](vendor-references/emilkowalski/_vendor-meta/LICENSE), [upstream notes](vendor-references/emilkowalski/_vendor-meta/UPSTREAM.md) |
| [kemiljk/skills](https://github.com/kemiljk/skills) by Karl Koch | 2 in `copy-and-content/`, 18 in `vendor-references/kemiljk/` | MIT: [license](vendor-references/kemiljk/_vendor-meta/LICENSE), [source notes](vendor-references/kemiljk/_vendor-meta/SOURCE.md) |
| [jakubkrehel/skills](https://github.com/jakubkrehel/skills) by Jakub Krehel | 1 in `copy-and-content/`, 9 in `vendor-references/jakubkrehel/` | MIT: [license](vendor-references/jakubkrehel/_vendor-meta/LICENSE), [source notes](vendor-references/jakubkrehel/_vendor-meta/SOURCE.md) |
| [heydamir/unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky | `unslop-ui` | CC BY 4.0: [license](ui-and-layout/unslop-ui/LICENSE), [source notes](ui-and-layout/unslop-ui/SOURCE.md) |
| `canvas-design` by Anthropic | `canvas-design` | Apache 2.0: [license](ui-and-layout/canvas-design/LICENSE.txt); bundled fonts carry their own OFL files |

Each author's `_vendor-meta/` folder holds the license and the upstream commit their skills were copied from. That license also covers the same author's skills in the other lanes. If you redistribute a skill, keep its license and credit with it.
