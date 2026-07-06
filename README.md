# THE Designer OS

A self-contained design system: one master orchestrator that routes every design gig to the right specialist skill — so every project runs through the same disciplined pipeline instead of a single generic prompt.

**Default deliverable: a real multi-file React + Tailwind + `shadcn` project** (Vite, or Next.js when routing/SSR/SEO matter). The OS never ships a single-file HTML page.

---

## Folder structure

```
THE Designer OS/
  README.md              - you are here
  PROMPT-TEMPLATE.md     - copy-paste prompts for the best output
  AGENTS.md / CLAUDE.md  - read-only directive for agents
  designer-os/           - THE ORCHESTRATOR (install this as a skill)
    SKILL.md             - the 6-stage pipeline + routing logic
    references/          - roster, playbook, typography, UX, style catalog, anti-slop
  specialists/           - the 20 design skills the orchestrator calls
```

### The 20 specialists, by role

**Design intelligence**
- `ui-ux-pro-max` - searchable, evidence-backed knowledge base (styles, palettes, product reasoning, UX rules)

**Taste + anti-slop engines**
- `design-taste-frontend` - Design Read + tuning dials  (`design-taste-frontend-v1` = legacy)
- `high-end-visual-design` - premium / $150k-agency execution
- `gpt-taste` - awwwards / cinematic GSAP motion
- `emil-design-eng` - component "feel" + interaction craft
- `stitch-design-taste` - writes the DESIGN.md token spec

**Style modules**
- `minimalist-ui` - clean / editorial / document-style
- `industrial-brutalist-ui` - brutalist / terminal / blueprint

**Components + build**
- `shadcn` - official shadcn/ui component + registry engine
- `full-output-enforcement` - complete, unabridged code

**Brand + asset generation**
- `brandkit` - logo systems, brand boards, identity
- `imagegen-frontend-web` - one design comp per section
- `imagegen-frontend-mobile` - app screens in phone mockups
- `image-to-code` - pixel-accurate build from a visual target

**Motion**
- `review-animations` - motion QA against the craft bar
- `animation-vocabulary` - the precise name for any effect

**Redesign + product ops**
- `redesign-existing-projects` - audit-first upgrade of a live site
- `impeccable` - 24-command product/app design system

**Meta**
- `find-skills` - discover + install a missing capability

---

## How it works

`designer-os` is the front door. It runs a disciplined pipeline — **Intake -> Extract -> Direct -> Persuade -> Build -> Audit** — and at each stage hands the deep craft to the right specialist instead of building from one generic prompt.

Two specialists are cross-cutting:

- **`ui-ux-pro-max`** is the **design-intelligence layer** — a searchable, evidence-backed knowledge base the orchestrator queries at every stage to make each decision defensible with data, not taste alone.
- **`shadcn`** is the **component-composition engine** for the default React + Tailwind builds — registry search, the CLI, semantic-token discipline, and the composition rules that make component code correct and accessible before a taste engine styles it.

The full routing map lives in `designer-os/references/specialist-roster.md`; a worked end-to-end gig is in `designer-os/references/pipeline-playbook.md`.

---

## Using it

1. Read `PROMPT-TEMPLATE.md`, fill in a template, and paste it into a chat.
2. To install as active skills: install the folders under `specialists/` plus `designer-os/` via **Settings -> Capabilities**. The orchestrator invokes the specialists by name, so they need to be installed/available.
3. The specialists are self-contained here — this whole folder can be moved or shared as one unit.

## Note on how the orchestrator finds specialists

`designer-os` calls specialists by their skill **name** (e.g. "invoke `impeccable`"), not by file path — that's how a skill invokes another installed skill. The `specialists/` copy here is for portability and packaging: keeping the whole OS together in one place so nothing gets lost.
