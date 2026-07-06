# Reference Scraping — Extracting a Design System from Images/URLs

When the user shares reference images (screenshots, photos of a venue, competitor sites) or URLs, run this extraction BEFORE any design work. For URLs, fetch the page; for live sites where available, read the actual CSS custom properties — real hex beats guessed hex.

## What to extract (write every item down as tokens)

**1. Palette** — identify and name:
- Background base + surface levels (how many elevation steps?)
- Primary text, secondary text (note the opacity relationship)
- 1–2 accents and exactly where they're allowed to appear
- Estimate hex values from the image; state them explicitly. If a brand logo is in the references, its colors outrank everything else on the page.

**2. Type personality** — not the exact font (often unknowable from a screenshot) but its DNA: serif/sans/slab/mono, geometric vs humanist, tight vs airy, weight range used, display-to-body size contrast, letter-spacing habits. Then pick the closest excellent match from Google Fonts/Fontshare and note WHY it matches.

**3. Spacing density** — is this a dense UI (8–16px gaps, compact cards) or an airy editorial (96–160px sections)? Measure the vibe in numbers: estimated section padding, card padding, grid gap.

**4. Shape language** — border radius (sharp 0–2px / soft 8–12px / pill), border weight and opacity, shadow style (none / crisp / soft ambient / glow). These three define more of a site's "feel" than color does.

**5. Imagery treatment** — full-bleed vs framed, duotone/overlay habits, illustration vs photography, how images meet text.

**6. Layout DNA** — grid columns, symmetry vs deliberate asymmetry, where whitespace lives, nav pattern, hero structure, how sections transition (hard color switch / gradient / divider).

**7. Motion hints** (URLs only) — what animates, how fast, hover behavior.

## Output format

Produce a compact token block before building — CSS custom properties style:

```
--bg: #0B0F1A        --surface: rgba(255,255,255,0.05)
--text: rgba(255,255,255,0.9)   --text-2: rgba(255,255,255,0.6)
--accent: #5B8CFF     radius: 16px    border: 1px rgba(255,255,255,0.1)
type: humanist sans (→ "Instrument Sans"), display 64/1.1 -0.02em, body 17/1.6
density: airy — sections 120px, cards 32px, gap 24px
shadows: soft glow behind CTAs only    imagery: duotone, full-bleed heroes
```

## The extraction ethic

- **Extract, don't clone.** Same tokens, same personality — original layout, original copy, original sections. If the output would embarrass the user placed next to the reference, it's a clone.
- **Multiple references disagree?** Ask the user which one leads, or state your synthesis in one line ("Taking Ref A's palette and density, Ref B's type energy").
- **Reference is a bad design?** (It happens — clients pick weird references.) Extract what the client clearly LOVES about it (usually the color mood or one section), fix the rest silently, and don't insult the reference.
- **Reference is a physical place** (photos of a restaurant interior, product shots): extract the material palette — wood tones, tile color, lighting warmth, signage type — and translate to digital tokens. A warm-brick, Edison-bulb café should not get a cool blue-grey site.
