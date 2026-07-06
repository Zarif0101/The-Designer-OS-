# Pipeline Playbook — a full gig, end to end

This walks a real gig through all six stages so the specialist hand-offs are concrete. The specific skills named here are the *defaults*; swap per the routing logic in `specialist-roster.md`. The point is the sequence and the hand-offs, not the exact example.

---

## Worked example: "I got a client — a dental clinic wants a new website, here are two photos and their logo."

### Stage 1 — Intake
1. Invoke **`design-taste-frontend`** and state the Design Read out loud:
   > *Reading this as: local-service landing for anxious first-time patients, with a calm-clinical trust-first language, leaning toward warm-minimal + real photography + restrained motion.*
2. Dials from the read: `DESIGN_VARIANCE 4 / MOTION_INTENSITY 3 / VISUAL_DENSITY 4` (trust-first overrides the flashy default).
3. Ask Round 1 + Round 2 questions (business differentiator, the one visitor, the one action = "book an appointment", resources, type mood, output format). Stop when the brief restates in three sentences.

### Stage 2 — Extract
1. Scrape the logo + photos into tokens (palette from the logo, photo treatment, spacing density).
2. Invoke **`stitch-design-taste`** to write a **DESIGN.md** capturing those tokens as law.
3. Logo needs cleanup or a small identity system? Invoke **`brandkit`**. Fold its output back into DESIGN.md.

### Stage 3 — Direct
1. The Design Read points at warm-minimal → lead the shortlist with **`minimalist-ui`**, offer one trust-heavy alternative and one warmer-premium alternative.
2. On confirmation, invoke **`minimalist-ui`** as the committed style and lock its tokens against the Stage 2 DESIGN.md (Stage 2 wins on conflicts).
3. Pick layer styles (light mode, subtle micro-interactions) yourself; state them.

### Stage 4 — Persuade
1. Map every planned section to a patient objection ("Will it hurt?", "Is it expensive?", "Can I trust this dentist?"). Cut any section that can't name its objection.
2. One primary CTA everywhere: **Book an appointment** (phrased as what happens next).
3. Social proof (reviews, before/afters) placed at the doubt moment. Run copy through `impeccable clarify` if labels/microcopy need a pass. Check against `ux-foundations.md`.

### Stage 5 — Build
1. Optional but recommended for a client gig: invoke **`imagegen-frontend-web`** to generate one comp per section, approve direction visually before writing code.
2. Build the site with **`minimalist-ui`** as the style engine; borrow `high-end-visual-design`'s spacing/whitespace discipline where it doesn't fight the minimal brief.
3. Invoke **`emil-design-eng`** for component feel — button `:active` states, appointment-form focus states, gentle `ease-out` reveals.
4. Apply **`full-output-enforcement`** throughout: complete code, no placeholders, all states (loading/empty/error) present.
5. Mobile-first, ≥44px targets, hero legible at 375px, WCAG AA computed.

### Stage 6 — Audit
1. **`impeccable audit`** → a11y/perf/responsive with P0–P3; fix P0/P1 before anything else.
2. **`impeccable critique`** → UX score + persona test as the anxious patient.
3. **`review-animations`** → motion craft review (explicitly invoked); fix flags via `emil-design-eng`, re-review.
4. Run the two-altitude AI-slop check: could someone guess "dental site = blue + tooth icon + stock smile"? If yes, rework. `impeccable polish` for the final pass.
5. Ship, then state which specialists ran, so the client-facing work is legible.

---

## Route-selection cheatsheet (which engine leads Stage 3/5)

| Brief signal | Style/engine lead | Motion engine | Fidelity path |
|---|---|---|---|
| Clean / editorial / workspace | `minimalist-ui` | `emil-design-eng` (subtle) | code direct |
| Raw / terminal / data-heavy | `industrial-brutalist-ui` | minimal, mechanical | code direct |
| Premium / Apple / Linear-tier | `high-end-visual-design` | `high-end-visual-design` springs | `imagegen-frontend-web` → code |
| Awwwards / cinematic scroll | `gpt-taste` | `gpt-taste` GSAP | `imagegen-frontend-web` → code |
| Must match a screenshot | `image-to-code` | per target | `image-to-code` (image→code) |
| Mobile app screens | `imagegen-frontend-mobile` | per platform | comps → code |
| Dashboard / app / tool UI | `impeccable craft` | `impeccable animate` | `impeccable` sub-commands |
| Existing site upgrade | `redesign-existing-projects` | audit existing first | preserve vs overhaul |

## Non-interactive / "just go" mode

If the user provides no answers and wants output immediately: invoke `design-taste-frontend` to infer a Design Read from whatever context exists, state the assumed brief in three lines, pick the single best-fit style module, generate tokens inline, build with `full-output-enforcement`, and self-run the Stage 6 slop check. Wrong assumptions stated up front are cheap to correct; a stalled pipeline is not.

## The one rule that makes orchestration work

Announce each hand-off in one line ("Extracting tokens with `stitch-design-taste`", "Handing the motion audit to `review-animations`"). The value of THE Designer OS is that the *right specialist does each part* — if the routing is invisible, it just looks like one more generic build.
