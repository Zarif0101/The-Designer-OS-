# Gig Intake — Resource Protocol & Placeholder System

## The resource ask (Round 1 of intake)

Ask for these as part of intake Round 1 — batched, never drip-fed one at a time. (Design-changing questions get further rounds per SKILL.md Stage 1; the *resource* ask itself happens once.)

1. Real photos (venue, product, food, team) and logo/brand files
2. Hard data: services/menu with prices, hours, address, phone, email, socials
3. Reference images or URLs of sites/businesses whose look the client wants
4. Real testimonials/reviews the client owns, and anything the client has written about themselves
5. Domain/brand name if it exists

Frame the ask as a professional intake, not a blocker: "Send whatever you have — I'll start either way."

## The silence rule

If the user provides nothing (or says "just make it"), that means one of two things: it's a mock/spec/portfolio piece, or resources arrive later. **Both mean: build now.** Never stall waiting for assets. Never repeat the ask more than once per gig.

## The placeholder system (mock builds)

Placeholders must be disciplined enough that the mock sells the vision AND swaps cleanly:

- **Business facts**: invent plausible, locally-correct specifics — a Dhanmondi address, a realistic BDT price range, believable hours. Vague placeholders ("123 Main St", "Lorem ipsum") kill the pitch; a client can't imagine themselves inside lorem ipsum.
- **Images**: use CSS-crafted stand-ins — gradient/mesh panels, duotone blocks, or type-led sections designed to look intentional without photos. Never hotlink random stock of some other restaurant's food; the client will notice it isn't theirs, and it sets a false expectation. If a photo-led direction truly needs imagery to sell, use clearly-neutral texture/abstract imagery and label the swap.
- **Testimonials**: write 2–3 realistic ones marked in code comments as `<!-- PLACEHOLDER: replace with real review -->`. Realistic means: specific complaint-turned-praise, first name + neighborhood, no five-star gushing.
- **Every placeholder gets a code comment tag** `PLACEHOLDER:` so the swap is a grep, not an archaeology dig.

## The swap list

When delivering a mock, end with a short "To make this real, send me:" list — usually 4–6 items (hero photo, menu with prices, phone number, 2 reviews, logo). This doubles as the user's client-followup checklist and makes you look like an agency with a process.

For every VISUAL placeholder, also write a generation-ready AI prompt per `references/asset-briefs.md` (delivered as `ASSET-BRIEFS.md`) — the user generates assets with external AI tools, so each placeholder should be fillable two ways: real client asset, or generated asset from your brief.

## Client-facing framing (the user is selling thi