# Typography System — Half the Design

Type is the first thing a visitor's brain processes and the loudest signal of quality. A template with great type beats a great layout with template type. Do NOT pick fonts by vibe at build time — run this system.

## The process (every gig)

1. **Personality first.** Write one sentence: "This type should feel ___ and ___" (e.g. "precise and expensive", "warm and handmade"). Derive it from the business + chosen style, and confirm it in intake Round 2 with concrete named options, not adjectives.
2. **Pick the pairing recipe** for the chosen style (below). 2 families max; often 1 family with a strong weight range is better.
3. **Build the scale** (below), set it as tokens, never type a font-size outside it.
4. **Set rhythm and measure**, then apply optical corrections.
5. Audit with the type checklist in quality-audit.md.

## Pairing recipes by style family

One high-character display + one workhorse body — contrast in style, matched in mood. Sources: Google Fonts (default), Fontshare (the anti-Inter move: Satoshi, Clash Display, General Sans, Switzer). Verify current availability when fetching.

| Style family | Display | Body | Notes |
|---|---|---|---|
| Minimalism / Flat 2.0 | General Sans, Switzer, Instrument Sans (700–800) | same family 400–450 | One family, big scale contrast does the work |
| Swiss / Bauhaus | Archivo (expanded weights), Space Grotesk | Inter Tight, Archivo 400 | Neutral authority; tighten display tracking hard |
| Editorial / Art deco | Fraunces, Cormorant, Newsreader (display cuts) | Source Serif 4, or clean sans (Inter Tight) | Serif display is the personality; body must be quiet |
| Organic / Nature | Fraunces (soft axis), Lora | Nunito Sans, Karla | Rounded warmth without childishness |
| Brutalism / Tactile | Archivo Black, Space Grotesk 700, or system stack | IBM Plex Mono, system sans | Mono accents for labels/metadata |
| Glassmorphism / Liquid Glass / SaaS dark | Clash Display, Space Grotesk, Geist | Geist, Inter Tight 400 | Slight negative tracking everywhere; avoid warm serifs |
| Retrofuturism / Y2K | Bricolage Grotesque, Archivo Expanded, one pixel face (Silkscreen) for accents ONLY | Space Grotesk, Inter Tight | Kitsch lives in display; body stays modern |
| Maximalism / Anti-design | One WILD display (Velvetyne finds, Climate Crisis) | Extremely plain body (Inter Tight, Helvetica stack) | The plain body is what makes the wild display readable |
| Illustrative / Kids | Plus Jakarta Sans, Baloo 2 (sparingly) | Nunito Sans | Illustration carries charm; type carries clarity |

**Banned defaults:** Inter-for-everything, Roboto-for-everything, Poppins-for-everything, Montserrat display + Open Sans body (the 2019 template handshake), Lobster, Pacifico anywhere.

## The scale (tokens, not vibes)

Pick a ratio by energy: 1.2 (minor third — dense product UI), 1.25 (major third — default), 1.333 (perfect fourth — editorial/bold marketing).

From 16–17px body (never smaller), generate: caption (÷ratio), body, lead (×1 step), h3/h2/h1 up the ratio, display = h1 × 1.5–2 with `clamp()` for fluidity, e.g. `clamp(2.5rem, 1rem + 6vw, 6rem)`.

- Weights: pick 3 max (e.g. 400/600/800). A scale step + weight step together signal a hierarchy level; changing only one signals a minor level.
- Line height: display 1.05–1.2, headings 1.2–1.3, body 1.5–1.7, captions 1.4.
- Tracking: display −0.01 to −0.03em (large type looks loose by default); body 0; ALL-CAPS labels +0.05 to +0.1em with size ≥11px.
- Measure: body 60–75ch desktop; never full-bleed paragraphs. Hero subcopy 40–55ch.

## Rhythm and craft

- Vertical rhythm: spacing between text blocks comes from the spacing scale; heading margin-top ≈ 2× its margin-bottom (headings belong to what follows).
- Hierarchy pairs: every heading level is visually distinguishable from adjacent levels at arm's length. If h2 and h3 look the same, the scale ratio is too small for the design.
- Optical corrections: align type by its optical edge (bullets/quotes hang outside), true quotes and apostrophes (’ not '), non-breaking spaces before short last words in display copy to kill orphans, `text-wrap: balance` on headings, `text-wrap: pretty` on paragraphs where supported.
- Numbers: `font-variant-numeric: tabular-nums` in tables/prices/stats.
- Never fake: no faux-bold/faux-italic (load the real weight), no stretched/squished type, no letter-spaced lowercase body.

## Loading discipline

≤2 families, subset to used scripts, `font-display: swap`, preload the display face's main weight, variable fonts when they reduce total bytes. For local-market gigs on hostile bandwidth: consider a styled system stack (`-apple-system, "Segoe UI", Roboto...`) and spend the personality budget on scale, weight, and spacing instead — great type ≠ downloaded type.

## Bengali / multilingual gigs

For Bangladesh clients, Bangla type is a craft area, not an afterthought:

- Pairings: **Noto Serif Bengali** (editorial/premium), **Noto Sans Bengali** or **Hind Siliguri** (UI/body), **Baloo Da 2** (friendly/food). Match weight range to the Latin partner.
- Bengali script runs visually larger and taller than Latin at equal font-size: set Bangla body ~0.95–1em against Latin metrics and test line-height ≥1.7 — conjuncts and matras clip at tight leading.
- Never let a Latin-only font fallback render Bangla (tofu or mismatched system default = instant trust kill). Declare the Bengali family explicitly in the stack, subset it, and test the ৳ taka sign, Bengali numerals (০১২৩), and long conjunct words.
- Mixed-script lines (menu item in Bangla + price in Latin digits): align by baseline and use tabular numerals.

## Type is the style

In half the catalog's styles (Minimalism, Swiss, Brutalism, Editorial), typography IS the design direction — there is no decoration to hide behind. Budget your effort accordingly: on these gigs, expect to spend more time on the type tokens than on any other system.
