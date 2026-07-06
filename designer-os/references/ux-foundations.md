# UX Foundations — The Ten Theories Every Decision Answers To

These are not trivia. Each theory converts into operating rules and one audit question. When you make a layout call you can't defend with one of these, you're decorating, not designing.

## 1. User-centered design
Optimize for the real visitor from intake, not for assumptions or for what impresses other designers.
- Every design decision traces to "the one visitor" — their device, bandwidth, literacy, skepticism.
- When the user's request conflicts with their visitor's needs (e.g. "autoplay music"), advocate for the visitor once, clearly, with the reason — then respect the final call.
- **Audit:** name the visitor; walk their journey top-to-bottom; did any section serve the designer's ego instead of them?

## 2. Information architecture
Screens and flows must feel findable before they feel pretty.
- Order sections by the visitor's question sequence: What is this? → Is it for me? → Can I trust it? → What does it cost? → What now?
- Navigation labels are the visitor's words, not the business's org chart ("Menu", not "Culinary Offerings").
- One page = one job. Content serving a different job gets its own page or gets cut.
- **Audit:** can a first-time visitor predict what's behind every nav item and every scroll?

## 3. Cognitive load theory
Every element the eye must process costs attention; attention spent on decoding is stolen from deciding.
- Chunk content: 3–5 items per group, one idea per section, progressive disclosure for detail (tabs/accordions used honestly).
- Remove before adding: the default fix for a weak section is subtraction.
- Forms: only fields the business will actually use; group related fields; sensible defaults.
- **Audit:** for each viewport, what can be removed without losing meaning? If something can, why is it there?

## 4. Gestalt principles (proximity, similarity, closure, continuity)
The eye groups by nearness, likeness, and continuity — layout logic either exploits this or fights it.
- Proximity: related items sit closer to each other than to unrelated ones — space BETWEEN groups ≥2× space WITHIN groups.
- Similarity: same role = same treatment (all secondary buttons identical, all card titles identical). Difference must signal a real difference.
- Continuity/closure: align edges to shared lines; the grid completes what the eye starts.
- **Audit:** squint test — do related things visually clump? Does anything look grouped that isn't related?

## 5. Hick's law
Decision time grows with the number and complexity of choices.
- One primary CTA per page. Nav ≤5 items on landing pages. Pricing: 3 tiers with one recommended.
- Choice-heavy content (12-item menu, 20 services) gets categorized into ≤5 groups before display.
- Every additional link above the fold is a tax on the primary action — count them, justify them.
- **Audit:** at each decision point, how many options compete? Can any be removed, grouped, or deferred?

## 6. Fitts's law
Time to hit a target depends on its size and distance — controls must be easy to reach and hit.
- Touch targets ≥44×44px with ≥8px separation. Primary CTA is the biggest tappable thing in its viewport.
- Mobile: primary action in thumb reach (bottom half); sticky CTA/call bar for local gigs.
- Full-card hit areas for cards; label+input both clickable; no 12px text links as primary paths.
- **Audit:** on a 375px screen, can a thumb hit every interactive element first try?

## 7. Visual hierarchy
The most important thing must be seen first — hierarchy is built, not hoped for.
- One dominant element per viewport; size, weight, color, position, and whitespace all vote for the SAME element. Split votes = mush.
- The primary CTA is the only element in its accent treatment (this is why the accent budget exists).
- Type scale enforces hierarchy mechanically — see typography.md.
- **Audit:** blur test (squint or blur the page) — what pops first, second, third? Is that the intended order?

## 8. Accessibility and inclusive design
The product must work for more people than the ideal-eyed, mouse-wielding, fast-connection visitor.
- WCAG AA computed: 4.5:1 body, 3:1 large text/UI. Semantic HTML, real heading tree, one h1.
- Keyboard: everything reachable, visible focus-visible states, logical order. Screen readers: alt text with meaning, labels on icon buttons, aria-hidden on decoration.
- Color never carries meaning alone; reduced-motion respected; text resizable to 200% without breakage.
- **Audit:** run the contrast math on the worst pairs; tab through the whole page; read the heading tree aloud.

## 9. Design-systems thinking
Consistency and scalability come from designing tokens and components, not pages.
- Tokens first (color ramp, spacing scale, radius, type scale, shadows), then components, then layouts. Grep for one-off values before shipping.
- A component behaves identically everywhere it appears; variants are designed, not improvised.
- The system should let a stranger extend the page without visual drift.
- **Audit:** could someone build a second page from your tokens alone and have it look like the same site?

## 10. Conversion and behavior design — without manipulation
The UI supports action; it never tricks. (Full toolkit in psychology-conversion.md.)
- Reduce friction toward the action the visitor already wants; never fabricate urgency, hide costs, shame-decline ("No, I hate saving money"), or pre-check consent.
- Loss aversion, anchoring, social proof: use only with TRUE claims and real numbers.
- The ethical line: would the visitor, fully informed, thank you for this pattern? If not, cut it.
- **Audit:** find every persuasion device on the page; verify each is honest and reversible.
