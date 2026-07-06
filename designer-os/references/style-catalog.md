# Style Catalog — 30 Design Directions with Fit Guidance and Execution Specs

Commit to ONE primary style per build; add layer styles deliberately. Mixing primaries is how templates happen.

**Contents:** How to choose → Fit matrix → Trend radar → Primary styles (23) → Layer styles (7) → Local-market layer.

## How to choose

1. Filter by the fit matrix below against the business psychology and the one visitor from intake.
2. Build a shortlist of 3–4, each with a one-line "why it fits". Recommend one.
3. Ask the user (AskUserQuestion). If they defer or the run is non-interactive: choose the strongest fit and state why in two lines.
4. References trump fashion: if the extracted design system implies a style, lead the shortlist with it.
5. After the pick, execute that style's spec exactly. Half-committed style = no style.

## Fit matrix

| Business energy | Strong fits | Usable | Avoid |
|---|---|---|---|
| Trust-critical (clinic, law, finance) | Minimalism, Swiss, Editorial, Light mode | Flat 2.0, Bauhaus | Glassmorphism, Y2K, Anti-design, Maximalism |
| Appetite/experience (restaurant, café, hotel) | Editorial, Organic, Nature-inspired, Illustrative | Art deco (fine dining), Maximalism (street food) | Cold dark themes (unless nightlife/fine dining), Neumorphism |
| Tech/product (SaaS, dev tools, AI) | Bento, Minimalism, Glassmorphism, Liquid Glass, Dark mode | Flat 2.0, Motion-first, Immersive 3D | Skeuomorphism, Art deco, Y2K |
| Youth/culture (streetwear, music, events) | Brutalism, Tactile brutalism, Y2K, Anti-design, Maximalism | Retrofuturism, Motion-first | Corporate minimal, Light-mode-safe anything |
| Craft/premium (studio, jewelry, interiors) | Minimalism, Editorial, Art deco, Organic | Swiss, Illustrative | Bento, Flat, Neumorphism |
| Kids/education/community | Illustrative, Flat 2.0, Organic | Card-based layouts, Nature-inspired | Brutalism, Dark mode, Liquid Glass |
| Wellness/sustainability | Nature-inspired, Organic, Minimalism | Editorial, Light mode | Y2K, Immersive 3D, Maximalism |

## Trend radar (verify with a search when the user asks for "trending" — trends outrun training data)

As of 2026: restrained glassmorphism survives as a hierarchy tool; Liquid Glass (Apple-style refractive material) is the premium evolution. Bento matured into active grids. Brutalism swung to tactile brutalism. Dark mode is a standard theme, not a trend. Dated/overdone: purple-gradient-on-dark AI aesthetic, fake 3D blobs, heavy WebGL that dies on mid-range phones, particle backgrounds, kinetic type demos that never ship.

---

# PRIMARY STYLES

## Reduction family

### Minimalism
Whitespace does the decoration's job — nowhere to hide, so craft is exposed.
- Section padding 96–160px desktop / 64–96px mobile. If it feels too empty, it's probably right.
- One excellent typeface at strong scale contrast (16–17px body vs 56–96px display), display tracking −0.01 to −0.03em.
- Near-black on near-white (#111 on #FAFAF8 beats #000/#FFF). One accent, ≤3 appearances per page.
- 1px low-contrast borders (8–12% opacity); zero or one very soft ambient shadow.
- Type pairing: single family, wide weight range (e.g. Söhne-like: General Sans, Switzer) or one display serif moment.
- Failure mode: empty ≠ minimal. Minimalism with weak type is just a blank page.

### Flat design
Pure 2D honesty — zero shadows, zero gradients, color blocks and typography only.
- Bold flat color fields, crisp geometric shapes, generous solid buttons.
- Hierarchy carried entirely by size, weight, and color — which makes the type scale critical.
- Fits: infographic-heavy content, civic/institutional sites, brands wanting approachable clarity.
- Failure mode: without depth cues, affordances vanish — buttons must *look* like buttons via shape + color convention.

### Flat 2.0 (semi-flat)
Flat philosophy with just enough depth to restore affordance — the pragmatic default of modern product design.
- Flat surfaces + one soft shadow level for elevated elements (cards, primary CTA), subtle hover lifts (2–4px translate + shadow).
- Restrained accent gradients allowed on the primary action only.
- Fits: SaaS, dashboards, apps, anything where usability outranks art direction.
- Failure mode: shadow inflation. If more than 2 elevation levels exist, it's drifted out of the style.

### Swiss style (International Typographic Style)
The grid IS the design — mathematical layout, objective typography, content supremacy.
- Strict modular grid (12-col, visible logic), flush-left ragged-right, sans-serif (Helvetica-lineage: Inter Tight, Neue Haas alternatives — Archivo, Instrument Sans).
- Huge scale jumps (body 16px → display 80–120px), red or one primary accent, generous negative space, photography over illustration.
- Fits: portfolios, agencies, architecture, cultural institutions, trust-critical businesses wanting authority.
- Failure mode: rigidity without rhythm. The grid must create tension (asymmetric placement within it), not a spreadsheet.

### Bauhaus-inspired
Form follows function, expressed with primary geometry — circles, triangles, rectangles as compositional actors.
- Primary-adjacent palette (red/blue/yellow tuned to brand), thick geometric shapes as section devices, strong diagonals.
- Geometric sans (Futura-lineage: Jost, Poppins used sparingly, Space Grotesk) with tight disciplined scale.
- Fits: design studios, education, museums, brands with heritage-modern tension.
- Failure mode: clip-art geometry. Shapes must structure the layout (dividing, framing, anchoring), not decorate corners.

## Expression family

### Maximalism
Controlled abundance — dense layers, saturated color, pattern-on-pattern, but under a strict grid so it reads as art direction, not chaos.
- 3–4 pattern/texture layers max per viewport; one dominant per section. Clashing colors chosen ON PURPOSE from a fixed palette of 5–6.
- Display type is huge and characterful; body text stays disciplined (readability is the contract that lets everything else go loud).
- Fits: fashion, food with attitude, festivals, brands fighting for attention in young markets.
- Failure mode: everything loud = nothing loud. Quiet zones between loud sections are what make loudness land.

### Brutalism
Raw, unpolished, anti-corporate — system fonts, harsh contrast, exposed structure, deliberate ugliness that signals honesty.
- Default-looking type at extreme sizes, underlined blue-ish links, visible borders, flat unstyled tables, monospace accents.
- No decorative images; content and hierarchy carry everything.
- Fits: art projects, zines, developer tools with attitude, anti-establishment brands.
- Failure mode: accidental ugliness. Brutalism is a precise imitation of rawness — alignment and spacing are still exact underneath.

### Tactile brutalism (neo-brutalism)
Raw executed with precision — components that feel physical and pressable.
- Solid 2–3px borders, hard offset shadows (4–8px, 0 blur), 0–4px radius, unapologetic background colors.
- Chunky grotesk or mono accents; buttons visibly displace on click (translate + shadow collapse).
- Strict spacing scale underneath — brutalism without a grid is just mess.
- Fits: youth brands, indie products, portfolios, event pages.
- Failure mode: soft shadows or big radii sneak in and the physicality dies. Commit.

### Anti-design
Deliberate rule-breaking as the aesthetic — overlapping elements, mixed fonts, "wrong" colors, cursor chaos.
- Break at most 3 named rules and obey every other one flawlessly; the contrast between broken and obeyed is the style.
- Navigation and the primary CTA remain findable and usable — rebellion never taxes the visitor's goal.
- Fits: experimental studios, music/culture drops, campaign microsites. Almost never right for a client's main commercial site — say so if asked.
- Failure mode: unusable chaos. Anti-design is a styling layer over sound UX, or it's just a broken page.

## Material & depth family

### Skeuomorphism
Digital surfaces imitating real materials — leather, paper, brushed metal, realistic switches and dials.
- High-fidelity textures, realistic lighting (one consistent light source), object shadows with true perspective.
- Modern usage: one or two skeuomorphic hero objects (a real-looking card, ticket, book) inside an otherwise clean layout — not full-page texture.
- Fits: products tied to a physical object (print shop, instruments, coffee gear, board games).
- Failure mode: 2010 iOS pastiche. Textures must be sharp, consistent, and few.

### Neumorphism
Soft extruded surfaces — elements pressed out of or into the background via dual light/dark shadows.
- Background and element share one hue family; dual shadows (light top-left ~ −6px, dark bottom-right ~ +6px, blur 12–16px); radius 12–20px.
- CRITICAL contrast problem: neumorphism fails WCAG easily. Text and icons must be strongly contrasted even when surfaces are soft; add a real accent color for states.
- Fits: calculator/utility UIs, music controls, smart-home dashboards — small surfaces, not full marketing sites.
- Failure mode: everything soft = nothing clickable. Reserve the pressed state for actual presses.

### Glassmorphism
Frosted translucent panels over a glowing scene. Most-botched style in the catalog — failure mode is grey mush.
- Base: deep tinted dark (#0A0E1A-family), never flat #000. Radial/mesh glow behind key sections — glass must sit OVER something.
- Panels: rgba(255,255,255,0.04–0.08), backdrop-blur 12–24px, 1px border rgba(255,255,255,0.08–0.15), radius 16–24px.
- Text: body rgba(255,255,255,0.85–0.92), secondary 0.55–0.65 — verify 4.5:1.
- 2026 usage: glass as wayfinding (nav, active panel), not everything-glass. One luminous accent.
- Fits: AI/dev-tool SaaS, fintech dashboards, nightlife.
- Premium tell: layered depth — glow behind, glass middle, crisp text on top.

### Liquid Glass
The refractive evolution of glassmorphism — panels behave like optical material: they bend, magnify, and catch light, not just blur.
- Everything from glassmorphism, plus: specular highlight edges (1px inner top border at rgba(255,255,255,0.25–0.4)), subtle chromatic fringe on edges, background elements slightly distorted/scaled behind panels (SVG filter or scaled duplicate at low opacity).
- Motion sells it: panels respond to scroll/pointer with tiny parallax of the refracted background (2–6px). Respect reduced-motion.
- Fits: premium consumer tech, design tools, Apple-adjacent product aesthetics.
- Failure mode: performance. Cap refractive panels at 2–3 per page; test on mid-range mobile.

### Immersive 3D
Dimensional objects/scenes as the hero experience — WebGL or well-faked CSS 3D.
- One hero scene, not scattered 3D trinkets. Progressive enhancement: page must fully work with the 3D layer absent (static render fallback image).
- Lighting, materials, and palette obey the design tokens; 3D that ignores the palette reads as pasted-in.
- Budget: lazy-load the scene, ≤1.5MB assets, cap device pixel ratio, pause off-screen.
- Fits: product configurators, hardware launches, portfolio flexes, gaming.
- Failure mode: a spinning blob that costs 4MB and says nothing. The object must BE the product or the story.

## Era & culture family

### Retrofuturism
Yesterday's vision of tomorrow — chrome gradients, grids to the horizon, CRT glow, space-age optimism.
- Palette: deep space tones + neon accents (cyan/magenta/amber), scanline or grain texture at low opacity, glow shadows.
- Type: extended/wide display faces (Monument Extended-like: Archivo Expanded, Bricolage Grotesque) + mono body accents.
- Horizon grids, starbursts, orbital rings as section devices — 2 devices max, recurring.
- Fits: gaming, synth/music, crypto-adjacent, event brands.
- Failure mode: sticker-pack retro. Devices must be systemic (same glow, same line weight) not random clip-art.

### Y2K style
Late-90s/2000s web optimism — chrome, bubble shapes, pixel fonts, glossy buttons, cyber kitsch.
- Glossy pill buttons (hard highlight band), chrome/metallic text effects on display only, bubble/blob shapes, pixel or airbrushed accents.
- Palette: silver + one hyper-saturated candy color family; light backgrounds more authentic than dark.
- Type: one pixel/display face for headers + a clean modern body (the body is the sanity anchor).
- Fits: Gen-Z fashion, music drops, nostalgia campaigns.
- Failure mode: unreadability. The kitsch lives in display type and devices; body text and forms stay modern and boring.

### Art deco revival
Gatsby geometry with modern restraint — fans, sunbursts, stepped forms, gold lines on deep grounds.
- Palette: 1–2 deep grounds (ink, emerald, burgundy) + metallic accent (gold as #C9A96A-family, used as thin lines/borders, never large fills).
- Symmetrical layouts, ornamental borders as section frames, geometric pattern strips as dividers.
- Type: high-contrast geometric display (Marcellus, Cormorant, Fraunces at display weights) + clean sans body.
- Fits: fine dining, luxury venues, weddings/events, boutique hotels, jewelry.
- Failure mode: ornament everywhere. Deco is discipline + one lavish moment per viewport.

## Layout-led family

### Editorial design
Magazine DNA — for storytelling brands, restaurants, studios, premium local businesses.
- Serif or high-character display, generous measure, drop caps or numbered chapters where fitting.
- Photography-led with disciplined art direction: consistent treatment (duotone/warmth), full-bleed moments, captions.
- Asymmetric layouts that resolve to a grid; pull quotes as devices.
- Premium tell: feels art-directed, like someone chose every image crop.

### Bento grid design
Dashboard-energy modular grid; great for SaaS/product features.
- Uneven but rhythmic tile sizes (1x1, 2x1, 2x2) on a strict gap grid (16–24px). Every tile earns its size by content weight.
- 2026 execution: active tiles — hover expands, plays, or reveals a data layer. One hero tile dominates.
- Danger: bento as decoration for content with no modularity. If every tile is icon+title+sentence, it's a features grid cosplaying as bento.

### Illustrative design
Custom illustration as the visual voice — characters, scenes, spot illustrations doing the work photos usually do.
- ONE illustration style (line weight, palette, texture) generated/sourced consistently — mixed illustration styles are instant slop.
- Illustrations obey the design tokens' palette. Spot illustrations at consistent sizes; one hero scene.
- Type: friendly rounded or humanist sans (Nunito Sans, Karla, Plus Jakarta) — the illustration carries personality, type carries clarity.
- Fits: kids/education, community orgs, friendly SaaS, food brands with character.
- Failure mode: mismatched stock illustrations from three different packs.

### AI-generated visual style
AI imagery as a deliberate art direction — committed and curated, not filler.
- Write one master image-prompt defining subject treatment, lighting, palette, lens/texture; every image derives from it. Consistency is the entire game.
- Retouch/crop to the grid; recolor toward tokens where possible. Label usage honestly if the client asks.
- Never use AI imagery for: real food the restaurant serves, real team members, real interiors — visitors detect substitution and trust dies (see gig-intake placeholder rules).
- Fits: concept brands, editorial illustration substitutes, mood/atmosphere sections.
- Failure mode: uncanny obviously-AI filler with six fingers and melted text. Curate ruthlessly; generate 10, ship 1.

## Organic family

### Organic design
Soft, flowing, human — blob shapes, curved section dividers, asymmetric flow, hand-drawn warmth.
- Blob/curve library of 3–4 recurring shapes (not random per section), section transitions as curves (SVG dividers), radius 24px+.
- Palette: warm, low-saturation grounds + one saturated life-accent.
- Type: humanist sans or soft serif (Fraunces soft-axis, Recoleta-like: Lora, Gaegu only for accents).
- Fits: wellness, therapy, community, handmade products, food.
- Failure mode: blob soup. Shapes recur systematically or the page falls apart.

### Nature-inspired design
Organic's earthier cousin — botanical texture, natural materials, daylight palettes, sustainability signals.
- Palette from actual nature references (moss/terracotta/sand/sage — extract real hexes, don't guess), paper/linen texture at ≤4% opacity.
- Real botanical photography or consistent line-drawn botanical illustration; generous light; thin natural-tone rules.
- Type: serif-led (Fraunces, Newsreader) or humanist sans; ink tones instead of pure black.
- Fits: sustainability brands, skincare, farms/food origin stories, wellness retreats.
- Failure mode: greenwashing clichés (random leaves 🌿 as decoration). Nature must be in the palette, texture, and imagery system — not sticker leaves.

---

# LAYER STYLES (combine with a primary — you choose these, don't ask)

### Dark mode design
A designed dark theme, not inverted colors. Deep tinted ground (never #000), desaturated surfaces stepping lighter with elevation, text at 0.87/0.60 white alphas, accent luminosity boosted for contrast, shadows replaced by surface-lightening. Verify every pair at AA. Default for: dev tools, nightlife, gaming, cinema.

### Light mode design
The harder-than-it-looks default. Off-white grounds (#FAFAF8-family), near-black ink (#111–#1A1A1A), hierarchy via spacing and type scale (not grey soup — max 3 greys), shadows soft and barely-there. Default for: trust-critical, health, local businesses, content-heavy sites.

### Gradient-rich design
Gradients as material, not decoration. 2–3 stop gradients from adjacent hues (never full-rainbow), one mesh/radial hero moment, gradients recur in small echoes (button, link underline, border). Text never sits on the busiest gradient region without a scrim. Kill it entirely if the primary is Swiss, Brutalism, or Editorial.

### Motion-first design
Motion carries the narrative: scroll-driven reveals pace the story, sections choreograph (stagger 40–80ms), one signature moment (hero or premium moment). Rules: 150–350ms micro / 400–700ms scene, ease-out for entrances, transform+opacity only (no layout thrash), full `prefers-reduced-motion` fallback where everything is visible without motion.

### Micro-interaction design
Feedback craft layer: every press, toggle, hover, form event acknowledges the user within 100ms. Button press-down states, input focus glows in accent, success states with 200ms spring, hover states that reveal (not just recolor). This layer is nearly always ON for product UI; it's the difference between "site" and "software".

### Asymmetrical layouts
Tension layer over any grid-based primary: offset hero compositions (60/40, 70/30), elements crossing column boundaries deliberately, whitespace pooled on one side. Rule: asymmetry must resolve — every off-balance section is balanced by weight (type mass, color block, image) elsewhere in the viewport.

### Card-based design
Containment layer: content chunked into consistent card units — one radius, one elevation, one padding scale for ALL cards. Cards must be genuinely modular content (listings, menu items, plans); prose forced into cards is slop. Interactive cards get full-card hit areas (Fitts) with visible hover affordance.

---

## Local-market layer (applies over any style)

For local businesses (Dhaka restaurant, Chittagong clinic, any city law firm):
- Phone number and location are CONVERSION ELEMENTS. Click-to-call sticky bar on mobile is often THE primary action.
- Real place or deliberately type-led — never generic stock of someone else's food/office; visitors detect it instantly and trust dies.
- Local proof beats global polish: neighborhood names, "since 2011", "opposite [landmark]", Google review count.
- Performance budget: mid-range Android on spotty data. System fonts or ≤2 font files, compressed images, minimal JS. Speed is the design feature here.
- Style implications: prefer Light mode, Editorial, Organic, Minimalism; avoid Liquid Glass/Immersive 3D (data cost), ensure Bengali type support when content is Bangla (see typography.md).
