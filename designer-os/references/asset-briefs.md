# Asset Briefs — Hand-off Prompts for External AI Generation

The user generates images, video, 3D, and components with other AI tools (Midjourney, Flux, Nano Banana, Runway/Veo, 21st.dev, etc.). Whenever the build needs an asset you cannot produce — a hero photo, texture, video loop, 3D object, or a complex component — do NOT just leave a placeholder. Write a **generation-ready brief** the user can paste into their tool unchanged.

## Where briefs go

Deliver an `ASSET-BRIEFS.md` alongside the site whenever any visual placeholder exists. Each brief maps 1:1 to a `PLACEHOLDER:` tag in the code (same ID), so generate → drop-in → done. Order briefs by visual impact (hero first).

## Why briefs must be verbose

Generic prompts return generic assets, and a generic asset breaks the design system you just built. Every brief must lock the SAME tokens the site uses: exact hex values, lighting direction, mood words from the style spec, and the crop/aspect the layout expects. The brief is an extension of the design system, not a suggestion.

## Brief template (use for every asset)

```
### [ID matching the PLACEHOLDER tag] — [asset type]
Tool: [best-fit tool type: image model / video model / 3D / component library]
Prompt:
"[full paste-ready prompt]"
Specs: [exact px dimensions or aspect ratio] · [file format + transparency?] · [target weight, e.g. ≤300KB]
Placement: [where it sits, what text sits ON it — so the user can judge results]
Reject if: [2–3 concrete failure signs — wrong palette, busy center where the headline sits, watermark artifacts]
```

## Prompt construction rules by asset type

**Photography-style images (heroes, sections):** subject + environment + time of day/lighting + lens language ("35mm, shallow depth of field") + palette lock ("color grade toward #0A0E1A shadows and #C9A96A highlights") + composition note reserving negative space where the headline sits ("left two-thirds clean, subject right") + "no text, no watermark, no logos". For real-business gigs, remember gig-intake rules: AI images may set mood (sky, texture, abstract interior blur) but must NEVER fake the client's actual food/team/venue.

**Cutout PNGs (cloud, product float, decorative object):** name the single object + "isolated on transparent background, PNG" + light direction matching the page's shadow system + style anchor from the catalog spec ("soft volumetric cloud, slightly stylized, matte") + exact size and DPI.

**Textures/backgrounds:** "seamless/tileable" + scale ("subtle, reads as texture at 10% opacity") + the two hexes it must sit between.

**Video (hero loops, ambience):** subject + movement speed ("slow dolly, no cuts") + duration and loop ("6–10s seamless loop") + palette/lighting lock + "no people's faces" (usage safety) + resolution/aspect (1920×1080 or 9:16) + "shallow motion so overlaid text stays readable". Always specify what text sits on top and where.

**3D/illustration:** style anchor + material/lighting + camera angle + background (transparent or the page's ground hex) + "consistent with: [one-line master style]" so multi-asset sets match. For illustration sets, write ONE master style line and repeat it verbatim in every brief in the set — consistency is the whole game.

**UI components (from 21st.dev, Aceternity, shadcn ecosystems, CodePen):** name the pattern precisely ("glitch text hover effect", "animated bento card with spotlight border"), the framework target (plain CSS/JS vs React+Tailwind — match the gig's output format), and the restyle instructions: which tokens to replace (colors, radius, font-family) so the component disappears into the design system. State the interaction spec (trigger, duration, reduced-motion fallback).

## Example briefs

### HERO-BG-01 — cutout PNG
Tool: image model (transparent-background capable)
Prompt:
"A single soft cumulus cloud, slightly stylized with a matte painterly finish, lit from the upper left with warm late-afternoon light, subtle #C9A96A golden rim light on the top edge, isolated on a fully transparent background, PNG, no ground, no sky, no text, no watermark. Centered, whole cloud visible with soft edges."
Specs: 1600×900px · PNG with transparency · ≤400KB
Placement: floats behind the hero headline (top-right quadrant); headline in #111 sits over the empty left side.
Reject if: hard clipped edges, background not fully transparent, cool/blue lighting, more than one cloud.

### HERO-VID-01 — hero video loop
Tool: video model
Prompt:
"Neon-lit city street at night in the rain, cinematic slow dolly forward at walking pace, no cuts, seamless 8-second loop. Color grade: deep ink-blue shadows (#0A0E1A), electric cyan and magenta neon reflections on wet asphalt, light haze. Shallow depth of field, bokeh from distant signs. No readable text on signs, no faces in focus, no watermark. Calm, expensive mood — not chaotic."
Specs: 1920×1080 · MP4 (H.264) · 8s seamless loop · ≤4MB target
Placement: full-bleed hero background under a 40% #0A0E1A scrim; white display headline centered.
Reject if: visible cut/jump at loop point, readable signage, daylight tones, motion too fast to read overlaid text.

### FX-GLITCH-01 — UI component
Tool: component library (21st.dev / Aceternity) or code-gen AI
Prompt:
"React + Tailwind glitch-text hover component: on hover, the heading splits into RGB-offset layers (2–3px cyan/magenta offset) with a 300ms stutter animation, then settles. Trigger: hover and focus-visible. Must accept children, use font-family var(--font-display), color var(--ink). Include a prefers-reduced-motion fallback that swaps the glitch for a simple opacity fade."
Specs: single .tsx file, no external deps beyond Tailwind
Placement: section headings in the 'Features' band only — not body text.
Reject if: animation runs on load instead of hover, hardcoded colors/fonts, no reduced-motion path.

## Delivery integration

- Stage 5: as you place each `PLACEHOLDER:` tag, write its brief immediately — briefs written after the fact go vague.
- Stage 6 deliverable: site files + ASSET-BRIEFS.md + swap list. Mention in one line: "Each placeholder has a paste-ready generation prompt in ASSET-BRIEFS.md."
- When the user returns with generated assets, audit them against the "Reject if" lines before integrating — you wrote the acceptance criteria; enforce them.
