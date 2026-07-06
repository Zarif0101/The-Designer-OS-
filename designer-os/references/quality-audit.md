# Pre-Ship Quality Audit

Run in full before delivering. Fix failures — never ship with a note apologizing for them. The bar: looks like a premium agency billed five figures for it.

## UX & conversion (first — this outranks visuals)
- [ ] 3-second test: hero alone answers "what is this, who's it for, why care"
- [ ] Exactly ONE primary action; visually dominant (only element in its accent treatment); repeated at decision points
- [ ] Every section names the objection/need it resolves — cut any that can't
- [ ] Link/exit count minimized for the goal; nav ≤5 items on landing pages
- [ ] Social proof sits at the moment of doubt, is specific, and looks real
- [ ] Top 3 visitor objections answered somewhere on the page
- [ ] Forms: minimum fields, visible labels, inline errors, correct mobile input types, post-submit expectation set
- [ ] For local gigs: phone/location prominent, click-to-call works, map present

## UX foundations pass (run the ten audit questions in references/ux-foundations.md)
- [ ] Sections ordered by the visitor's question sequence (IA); nav labels in visitor language
- [ ] Squint test: related items clump, unrelated items don't (Gestalt); between-group space ≥2× within-group
- [ ] Choice count justified at every decision point (Hick's); options grouped/deferred where possible
- [ ] Blur test: size/weight/color/position all vote for the SAME dominant element per viewport (hierarchy)
- [ ] Thumb test at 375px: every target hittable first try, primary action in thumb reach (Fitts)
- [ ] Nothing on the page exists for the designer instead of the one visitor (user-centered)
- [ ] Every persuasion device is honest, reversible, and would survive the visitor knowing about it

## Anti-slop pass (run against references/anti-slop.md)
- [ ] Layout order derived from persuasion path, not hero→3-cards→testimonial template
- [ ] Earned variation exists — not all cards/sections uniform clones
- [ ] Zero emoji-as-icons; one icon set, one weight throughout
- [ ] No banned copy phrases; every headline passes the swap test and founder test
- [ ] No default AI palette (purple gradient on navy) unless genuinely extracted from brand/reference
- [ ] One premium moment a template couldn't produce — name it

## Visual craft
- [ ] Every color/spacing/radius/type value traces to the token block — grep for one-offs (13px, 27px, stray hexes) and fix
- [ ] Chosen style's execution spec (style-catalog.md) followed fully — no half-committed style, layer styles named
- [ ] Contrast computed: body ≥4.5:1, large text ≥3:1 — check worst pairs (text-on-accent buttons, secondary on dark, glass panels)
- [ ] Shadows/elevation follow a 2–3 level system
- [ ] Alignment is optical, not just mathematical

## Typography pass (run against references/typography.md)
- [ ] Max 2 families, pairing matches the style's recipe, none of the banned defaults (Inter/Roboto/Poppins-for-everything, Montserrat+Open Sans)
- [ ] All sizes from the modular scale tokens; weights limited to the chosen 3
- [ ] Line heights: display 1.05–1.2 / body 1.5–1.7; display tracking tightened; caps labels letter-spaced
- [ ] Measure 60–75ch body;