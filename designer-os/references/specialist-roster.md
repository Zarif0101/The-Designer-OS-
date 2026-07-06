# Specialist Roster — the design skills THE Designer OS routes to

This is the routing brain. Each specialist is a separately-installed skill that owns one craft deeply. THE Designer OS never re-implements what a specialist encodes — it **invokes** the specialist at the right stage and holds the quality bar around it. Do not edit the specialists; reference them.

How to read a row: **When to invoke** is the trigger; **Produces** is the deliverable it hands back; **Pipeline slot** is where it fits; **Hand-off** is what to do with its output.

---

## Design intelligence (the evidence layer)

### `ui-ux-pro-max`
- **What it's for:** The studio's *reference desk* — a searchable, evidence-backed design knowledge base so decisions are grounded in data, not taste alone. Bundles 50+ styles, 161 color palettes, 57 font pairings, 161 product types with reasoning rules, 99 UX guidelines, 25 chart types, and stack-specific rules for 10 tech stacks, with a BM25 search engine and a design-system generator.
- **When to invoke:** Cross-cutting — query it at almost every stage. Intake (product-type reasoning + recommended design system), Direct (style/palette match for the product type), Persuade (landing patterns + the 99 UX guidelines), Build (stack-specific implementation + performance rules), Audit (the priority 1→10 rule categories).
- **How to invoke:** it ships Python scripts, not just prose. From `specialists/ui-ux-pro-max/`:
  - `python scripts/search.py "<query>" --domain <style|color|landing|product|ux|typography|chart|icons|gsap>` — targeted search.
  - `python scripts/search.py "<query>" --stack <react|nextjs|vue|svelte|swiftui|react-native|flutter|shadcn|html-tailwind|…>` — stack-specific patterns.
  - `python scripts/search.py "<product/audience>" --design-system --variance <1-10> --motion <1-10> --density <1-10>` — a full recommended pattern + style + palette + spacing scale from the three tuning dials (pairs directly with `design-taste-frontend`'s dials).
- **Produces:** Ranked, sourced recommendations (pattern, style, palette, typography, guideline, or anti-pattern) you react against — the evidence behind a routing or design call.
- **Pipeline slot:** A layer over Intake → Direct → Persuade → Build → Audit, not a single step. It informs the other specialists; it does not replace them.
- **Hand-off:** Feed its recommendations into the Stage 2/3 tokens and the chosen style engine. Extracted tokens / DESIGN.md still win over any generic recommendation.

---

## Taste + anti-slop engines (the quality bar)

### `design-taste-frontend`
- **When to invoke:** Stage 1, on almost every marketing/landing/portfolio gig. The fastest way to converge a brief.
- **Produces:** A one-line **Design Read** (`page kind` × `audience` × `vibe` × `design family`) and three tuning dials — `DESIGN_VARIANCE`, `MOTION_INTENSITY`, `VISUAL_DENSITY` — inferred from the brief. Anti-default discipline (no AI-purple gradients, centered-hero-over-mesh, Inter + slate-900).
- **Pipeline slot:** Intake. Sets the direction the rest of the pipeline sharpens.
- **Hand-off:** Carry the Design Read + dial values into Stage 3 style selection and Stage 5 build.
- **Note:** `design-taste-frontend-v1` is the legacy version — only use it if a project explicitly depends on v1 behavior. Default to v2 (`design-taste-frontend`).

### `high-end-visual-design`
- **When to invoke:** Stage 3/5 whenever the target is "premium / expensive / Apple-esque / Linear-tier / $150k agency."
- **Produces:** A build executed through a Variance Engine (vibe archetype × layout archetype), the **double-bezel** nested-container technique, **button-in-button** CTAs, custom cubic-bezier spring motion, macro-whitespace (`py-24`+), and an explicit banned-defaults list (Inter/Roboto, thick Lucide, 1px gray borders, harsh shadows, `linear` transitions).
- **Pipeline slot:** Direct (as the chosen style engine) + Build (as the execution engine).
- **Hand-off:** Its pre-output checklist folds into the Stage 6 audit.

### `gpt-taste`
- **When to invoke:** Stage 3/5 for "Awwwards / cinematic / motion-rich / heavy scroll / GSAP" gigs.
- **Produces:** A mandatory `<design_plan>` (RNG-seeded layout selection), strict **AIDA** page structure, the **2–3 line hero iron rule** (ultra-wide H1 containers), **gapless bento** (`grid-flow-dense`), and real GSAP ScrollTriggers (pinning, scrubbing, card-stacking). Bans cheap meta-labels ("SECTION 01") and invisible button text.
- **Pipeline slot:** Direct + Build for high-motion editorial/agency work.
- **Hand-off:** Motion output goes to `review-animations` in Stage 6.

### `emil-design-eng`
- **When to invoke:** Stage 5 for component-level "feel" — the invisible details. Also any time the user asks whether an interaction feels right.
- **Produces:** Emil Kowalski's craft philosophy applied — the Animation Decision Framework (should this animate at all?), exact easing (`ease-out`, no `ease-in` on entrances), `:active` press states, `transform-origin` correctness, "nothing appears from nothing" (`scale(0.95)` + opacity, never `scale(0)`). Reviews are delivered as a **Before/After/Why markdown table**.
- **Pipeline slot:** Build (polish) + Audit (review).
- **Hand-off:** Pairs with `review-animations` for the motion audit.

### `stitch-design-taste`
- **When to invoke:** Stage 2, to write the design system down in a form agents can follow.
- **Produces:** A semantic **DESIGN.md** enforcing premium anti-generic standards (strict typography, calibrated color, asymmetric layouts, perpetual micro-motion, hardware-accelerated performance).
- **Pipeline slot:** Extract. The DESIGN.md becomes token law for the build.
- **Hand-off:** Every later stage reads this file to stay on-brand.

---

## Style modules (pluggable primary directions)

### `minimalist-ui`
- **When to invoke:** Stage 3 for "clean / minimal / editorial / document-style / Notion-like / calm / workspace."
- **Produces:** Warm monochrome palette (bone/off-white, `#111` ink, `#787774` secondary), editorial serif + geometric sans + mono stack, flat bento with `1px #EAEAEA` borders and 8–12px radius, muted pastel spot accents, `<kbd>` keystroke UI, faux-OS window chrome. Bans: gradients, heavy shadows, `rounded-full` on large containers, Inter, emojis.
- **Pipeline slot:** Direct → Build as the committed style.

### `industrial-brutalist-ui`
- **When to invoke:** Stage 3 for "brutalist / terminal / blueprint / tactical / declassified / data-heavy raw / Swiss print."
- **Produces:** One of two substrates (Swiss Industrial Print light **or** Tactical CRT dark — never mixed), rigid blueprint grids via `grid; gap:1px`, extreme type-scale contrast (`clamp(4rem,10vw,15rem)` heavy sans + small mono), hazard red (`#E61919`) as the only accent, ASCII framing/crosshairs, halftone/scanline/noise degradation, zero border-radius.
- **Pipeline slot:** Direct → Build as the committed style.

Both style modules slot into the 30-direction `style-catalog.md` — the catalog names the direction, the module executes it.

---

## Brand + asset generation

### `brandkit`
- **When to invoke:** Stage 2 when the gig needs identity, not just a page — logo systems, brand-guidelines boards, identity decks, visual-world presentations.
- **Produces:** High-end brand imagery across minimalist/cinematic/editorial/dark-tech/luxury/developer-tool/consumer registers — intentional logo concepting, sparse typography, premium mockups, flexible grids. (Image generation.)
- **Hand-off:** Feed the extracted identity into the Stage 2 tokens / DESIGN.md.

### `imagegen-frontend-web`
- **When to invoke:** Stage 5, before code, when you want conversion-aware design references a coding model can recreate.
- **Produces:** **One separate horizontal image per section** (8 sections → 8 images), with composition variety, varied hero scales, a single consistent palette, and a narrative concept spine. Images only — no code.
- **Hand-off:** Pass the per-section comps to the build engine (or `image-to-code`).

### `imagegen-frontend-mobile`
- **When to invoke:** Stage 5 for mobile/app concepts — iOS/Android/cross-platform screens and flows.
- **Produces:** Premium app-native screen concepts inside subtle phone mockups, with strong multi-screen consistency, controlled palettes, and tasteful custom iconography. Images only.

### `image-to-code`
- **When to invoke:** Stage 5 when the output must be pixel-accurate to a visual target (for Codex-style visual builds).
- **Produces:** A workflow that generates large, section-specific design images first, deeply analyzes them, then implements the site to match — avoiding cards-in-cards, keeping heroes clean/spacious/laptop-visible.
- **Hand-off:** This one spans image → code; it is the bridge specialist when fidelity matters most.

---

## Motion

### `review-animations` *(explicit-invocation only)*
- **When to invoke:** Stage 6, on any build with motion. Does **not** self-trigger — you must call it.
- **Produces:** A review of animation/motion code against the Emil Kowalski craft bar (see its `STANDARDS.md`). Defaults to flagging; approval is earned.
- **Hand-off:** Fix flagged items via `emil-design-eng` / `impeccable animate`, then re-review.

### `animation-vocabulary`
- **When to invoke:** Any stage, when you need the exact name of a motion effect ("the bouncy thing when a popover opens" → Pop in).
- **Produces:** The correct term, for precise briefing of designers, coding models, or the imagegen skills. Naming only — not building.

---

## Redesign

### `redesign-existing-projects`
- **When to invoke:** Stage 1/6 whenever the gig is upgrading an existing site or app rather than greenfield.
- **Produces:** An audit-first upgrade — inventories current design, names the generic AI patterns, applies premium standards **without breaking functionality**, works with any CSS framework or vanilla CSS.
- **Pipeline slot:** Reframes Intake (preserve vs overhaul) and drives Audit.

---

## Engineering discipline + the deep design toolkit

### `shadcn` *(official shadcn/ui skill)*
- **What it's for:** The **component-composition engine** for React/Next + Tailwind builds — the official shadcn skill that turns "adapt proven components then restyle" into a real, rule-backed workflow. It owns the registry, the CLI, semantic-token discipline, and the composition rules that make component code correct and accessible *before* a taste engine styles it.
- **When to invoke:** Stage 5 on essentially every React + Tailwind build (the OS default) — apps, SaaS, dashboards, landing pages, form-heavy UI; Stage 6 to verify composition correctness. On image-first premium marketing pages the taste engines (`high-end-visual-design` / `gpt-taste`) lead the look, but `shadcn` still supplies the accessible component primitives underneath.
- **Produces:** Registry-sourced components installed via the CLI (`npx/pnpm dlx/bunx shadcn@latest search|add|docs|view`), composed to spec (Settings = Tabs + Card + form controls; Dashboard = Sidebar + Card + Chart + Table) and governed by its critical rules — `FieldGroup`+`Field` forms with `data-invalid`/`aria-invalid`, `gap-*` not `space-y-*`, `size-*` not `w/h`, semantic tokens (`bg-primary`, `text-muted-foreground`) not raw colors, `data-icon` on button icons, required titles on Dialog/Sheet/Drawer, full Card composition, base-vs-radix awareness.
- **Pipeline slot:** Build (the correct, un-styled skeleton) → then the taste engines push it past generic → Audit (re-check against its rules).
- **Hand-off:** Its accessible component structure is the floor; `high-end-visual-design` / `gpt-taste` / `emil-design-eng` restyle and add motion on top. Keep semantic tokens intact so Stage 2/3 tokens drive the theme (`shadcn`'s CSS variables become the token surface).
- **Note:** it also carries a sibling migration skill (`migrate-radix-to-base`) in its source repo; pull that in only for an explicit Radix→Base UI migration.

### `full-output-enforcement`
- **When to invoke:** Stage 5, on every code-writing task.
- **Produces:** Complete, unabridged output — bans placeholder patterns (`// ...rest of code`, "implement the rest"), enforces exhaustive generation, and handles token-limit splits cleanly.
- **Pipeline slot:** A constraint layered over the whole Build stage, not a step.

### `impeccable` *(a full command system, version 3.x)*
- **When to invoke:** Product/app UI, dashboards, and any time a design needs a *named operation* rather than a fresh build. Especially strong for non-marketing surfaces.
- **Produces:** 24 sub-commands across Build / Evaluate / Refine / Enhance / Fix / Iterate. Key ones this OS routes to:
  - `init` → project context (PRODUCT.md / DESIGN.md) — **Stage 1** for app work.
  - `document` → reverse-extract a DESIGN.md from existing code — **Stage 2**.
  - `extract` → pull reusable tokens/components into a system — **Stage 2/5**.
  - `craft` / `shape` → shape UX then build a feature end-to-end — **Stage 5**.
  - `clarify` → UX copy, labels, error messages — **Stage 4**.
  - `audit` (a11y/perf/responsive, P0–P3) / `critique` (UX scoring) / `polish` (final pass) — **Stage 6**.
  - `animate`, `colorize`, `typeset`, `layout`, `delight`, `bolder`, `quieter`, `distill`, `harden`, `onboard`, `overdrive`, `adapt`, `optimize`, `live` → targeted enhancement/fix passes at **Stage 5/6**.
- **Its own guardrails** (color contrast ≥4.5:1, no side-stripe borders, no gradient text, no default glassmorphism, cards top out at 12–16px radius, OKLCH, the "cream/sand default" warning) reinforce THE Designer OS anti-slop law — treat them as compatible, overlapping enforcement.

---

## Meta

### `find-skills`
- **When to invoke:** When a gig needs a capability none of the above cover — discover and install additional skills rather than faking it.

---

## Conflict resolution

When two specialists give different guidance, resolve in this order:

1. **Extracted tokens / DESIGN.md win** (Stage 2). Brand identity beats any generic default — including a `ui-ux-pro-max` recommendation or a default `shadcn` theme.
2. **The chosen style module wins** its own domain (a `minimalist-ui` build follows minimalist rules even where a maximalist engine would push harder). A style engine also overrides `shadcn`'s default look — `shadcn` provides correct structure and semantic tokens; the style engine decides how it looks.
3. **`emil-design-eng` and `impeccable` win on motion + interaction correctness** — craft-of-feel is not a style preference.
4. **On accessibility and structural correctness, `ui-ux-pro-max` and `shadcn` set the floor.** Their a11y/composition rules (contrast, touch targets, focus states, form structure, required titles) are non-negotiable minimums no taste engine may override — a prettier layout that fails them is a failed layout.
5. **The four laws win everything.** UX before beauty; typography is half the design; no AI slop; route, don't reinvent. `ui-ux-pro-max` is how you *prove* UX-before-beauty; `shadcn` is how you *route-don't-reinvent* on components.

Announce the routing decision to the user in one line whenever you switch specialists, so the pipeline stays legible.
