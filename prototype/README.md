# BandPay — Interactive Prototype

`bandpay-prototype.html` — a self-contained, clickable mockup of the full system in the
locked matte-black + metallic-gold language. **Open it in any browser** (no build, no
server). Uses the master logo from `../assets/LOGO.V1.0.png`.

## How to use
Each of the three phones is interactive — **tap/click inside a phone** to move through its
flow. The caption under each phone updates to explain the screen.

## What's mocked (three end-to-end journeys)

**① Core money + super loop**
Splash → Login → Profile setup (tax & super, s12(8) note) → Home dashboard →
Create gig (super auto-calculates) → Invoice (per-member split) → Payment tracker
(live pipeline to "super received by fund ≤7 days").

**② Subcontractor swap**
Band gig with a member out sick → Find-a-sub (money-verified players ranked by "Great Sub"
+ area) → Sub gig-card → Swap confirmed (sub's super isolated to the one gig, roster
auto-reverts, $3 swap fee, zero liability for the band).

**③ Social / hire network**
My public gig-card (skills + area + availability, verified stats, player endorsements) →
One-tap post-gig endorsement prompt (positive-only) → Band profile (**venue endorses the
band as a whole** — rebooking flywheel) → Venue view (endorse band + 1-tap rebook).

## Design fidelity
- Colours, type, components and tab bar follow `../docs/DESIGN_SYSTEM.md`.
- Endorsements are **positive-only**; venue→band (unit), musician→musician (individual),
  per the ruling in `../docs/SOCIAL_ENDORSEMENTS.md`.
- This is a visual/UX prototype only — no real logic, money, or backend.

## Next
Turn approved screens into the React Native component library (one screen at a time, each
approved before the next, per the design brief).
