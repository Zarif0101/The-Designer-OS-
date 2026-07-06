# Resource Directory — Inspiration, Icons, Fonts, Components, Systems

Curated toolkit. Use these instead of inventing from nothing or defaulting to AI-average choices. When browsing/fetching is available, actually consult them; when not, use them as quality bars from memory.

## Inspiration (Stage 3 — direction hunting)

| Site | Best for |
|---|---|
| [Awwwards](https://www.awwwards.com/websites/ui-design/) | Award-tier art direction; what "premium moment" looks like |
| [SiteInspire](https://www.siteinspire.com/) | Cleanly categorized by style/industry — fastest direction match |
| [One Page Love](https://onepagelove.com/) | One-pagers and landing pages — most local-business gigs live here |
| [Lapa Ninja](https://www.lapa.ninja/) | SaaS/marketing landing patterns |
| [Mobbin](https://mobbin.com/) | Product/app flows and real shipped UI |
| [Dribbble](https://dribbble.com/) / [Behance](https://www.behance.net/) | Visual experiments and case studies (beware: shots ≠ shippable) |
| [Designspiration](https://www.designspiration.com/) | Mood/style exploration beyond web |
| [Screenlane](https://screenlane.com/) / [Collect UI](https://collectui.com/) / [UI Garage](https://uigarage.net/) | Specific screen/element patterns (pricing pages, empty states, onboarding) |

Usage: pull 2–3 references for the chosen direction, run the reference-scraping protocol on them, then close the tab — inspiration is for tokens and structure, never for copying.

## Icons — the discipline

Icons are a top slop-source. Rules:

1. **One set, one weight, one size grid per project.** Mixing sets is instantly visible.
2. Defaults by tone: **[Lucide](https://lucide.dev/)** (clean modern default, huge coverage), **[Heroicons](https://heroicons.com/)** (web apps/dashboards, pairs with Tailwind), **[Phosphor](https://phosphoricons.com/)** (multiple weights — thin for editorial, fill for bold/brutalist), **[The Noun Project](https://thenounproject.com/)** (domain-specific glyphs the main sets lack — dental tools, biriyani, gavels).
3. Inline SVG (copy the path data), consistent stroke width, `currentColor` fill/stroke so icons obey the palette, sized on the type grid (16/20/24px).
4. **Missing icon?** Search the chosen set's nearest concept first; if nothing fits, ASK the user — never emoji, never a mismatched one-off, never a fake letter-in-circle.
5. Decorative icons get `aria-hidden="true"`; functional icon buttons get `aria-label`.

## Fonts

| Source | Use |
|---|---|
| [Google Fonts](https://fonts.google.com/) | Default source — reliable CDN, easy pairing |
| [Fontshare](https://www.fontshare.com/) | Free with editorial character (Satoshi, Clash Display, General Sans) — the anti-Inter move |
| [Typewolf](https://www.typewolf.com/) / [Fonts In Use](https://fontsinuse.com/) | See candidates in real sites before committing |
| [Velvetyne](https://velvetyne.fr/) | Experimental display type for bold/brutalist gigs |
| [MyFonts](https://www.myfonts.com/) | Commercial browsing when client has budget |

Pairing heuristic: one high-character display + one workhorse body, contrast in style but matched in mood. Load ≤2 families, subsets only, `font-display: swap`.

## Components

Adapt proven patterns, then restyle until origin is invisible:

- [shadcn/ui](https://ui.shadcn.com/) — copy-paste React patterns; the accessibility work is done
- [Radix UI](https://www.radix-ui.com/) — headless primitives when behavior is complex (menus, dialogs)
- [Flowbite](https://flowbite.com/) — ready Tailwind blocks for speed
- [Tailwind UI](https://tailwindui.com/) / [Untitled UI](https://untitledui.com/) — layout/pattern reference even without a license

Rule: a component ships only after its tokens (color, radius, shadow, spacing, type) are fully replaced by the project's tokens. A default-styled shadcn dialog in a brutalist site is slop.

## Design systems (pattern authority)

When unsure how a pattern should behave — form validation, data tables, navigation, empty states — check how the mature systems solve it: [Material](https://m3.material.io/), [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/), [IBM Carbon](https://carbondesignsystem.com/), [Fluent](https://fluent2.microsoft.design/), [Atlassian](https://atlassian.design/), [Polaris](https://polaris.shopify.com/) (commerce/admin), [Ant](https://ant.design/) (dense enterprise UI), [Lightning](https://www.lightningdesignsystem.com/). These are behavior references — the visual style stays yours.
