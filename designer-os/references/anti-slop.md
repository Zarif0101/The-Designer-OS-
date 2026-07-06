# Anti-Slop — The Enforcement Document

AI slop is statistically-average design: what a model outputs when nobody made decisions. Users can't always articulate it, but they feel it in seconds — and it reads as "cheap" regardless of how technically clean the code is. This file is the tells and their fixes. Read before building; audit against it before delivery.

## The layout tells

| Tell | Fix |
|---|---|
| Hero → 3 feature cards → testimonial carousel → CTA banner, in that order | Rebuild sections from the visitor's objection list (Stage 4). Sections earn their order by the persuasion path, not by template convention. |
| Every card identical: same height, same padding, same radius, same shadow | Introduce earned variation — hero card larger, one card image-led, weight follows content importance. Uniformity should be a choice, not a default. |
| Everything centered, symmetrical, evenly spaced | Deliberate asymmetry somewhere: offset hero, editorial column shift, one full-bleed break. |
| Every section same height rhythm (screen, screen, screen) | Vary section density — a thin proof strip between two big sections creates pacing. |
| Icon + title + two lines, times six | Cut to 3 with real substance, or replace icons with numbers, screenshots, or actual data. |

## The visual tells

| Tell | Fix |
|---|---|
| Inter/Poppins + purple-blue gradient on dark navy | Choose type with intent from Google Fonts/Fontshare (a grotesk with character, a serif, a slab). Palette from the brand/reference extraction, not from the AI-default gradient family. |
| Emoji as icons (🚀 ✨ 💡) | One icon library, one weight, everywhere. Non-negotiable. |
| Random stock photos (smiling handshake people, generic laptop desks) | Real photos, or intentional no-photo design (type-led, illustration, CSS craft). Fake authenticity is worse than none. |
| Gradient blobs / particle backgrounds as filler | Backgrounds must do a job (depth for glass, mood for hero) or be removed. |
| Every element has a shadow | Shadows are an elevation SYSTEM: 2–3 defined levels, applied consistently. |
| Rainbow of greys and near-duplicate colors in the code | Token discipline — if a hex isn't in the token block, it doesn't ship. |

## The copy tells

Banned outright: "Unlock your potential", "Empowering X", "Elevate your Y", "Seamless", "Revolutionize", "Effortless", "Take X to the next level", "Welcome to [name]" as a headline, "In today's fast-paced world", "Look no further", rhetorical-question headlines ("Ready to transform your business?").

Tests every line must pass:
- **Swap test**: could a competitor use this line unchanged? Rewrite.
- **Founder test**: would the actual owner say this sentence out loud to a customer? If it sounds like marketing, rewrite in their voice.
- **Specificity test**: does the line contain something checkable — a number, place, timeframe, named thing? At least one per section.

## The interaction tells

- Hover states that only change color slightly on everything equally → design 2–3 intentional interaction moments instead.
- Scroll-triggered fade-up on every single element, same duration, same easing → animate groups with stagger, or only the moments that pace reading.
- Buttons that do nothing in a demo → wire demo behavior or visually mark as demo.

## The structural root cause

Slop happens when generation starts before decisions. The cure is the pipeline itself: a named visitor, a named objection per section, extracted tokens, ONE direction, and a premium moment engineered on purpose. If you can't answer "what did I decide here and why," a generator decided it — and it will look like it.
