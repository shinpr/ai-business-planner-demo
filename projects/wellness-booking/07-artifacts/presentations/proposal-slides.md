---
marp: true
theme: default
paginate: true
style: |
  section {
    background-color: #FAFAF8;
    color: #2D2D2D;
    font-size: 26px;
    padding: 50px 70px;
  }
  h1 {
    color: #1A5F5E;
    font-size: 2.1em;
    margin-bottom: 0.4em;
  }
  h2 {
    color: #2D2D2D;
    font-size: 1.4em;
    margin-bottom: 0.3em;
  }
  strong {
    color: #1A5F5E;
  }
  li { margin-bottom: 0.4em; }
  .muted { color: #555; font-size: 0.7em; }
---

# Wellness Booking
## Resource-aware scheduling for recovery studios

**Audience**: Pilot Studio Owners / Operators  
**Presenter**: Shinsuke KAGAWA  
**Date**: 2025-12-17 (JST)

---

# The Problem

- Small recovery studios often book via Instagram DMs/phone + spreadsheets.
- This creates recurring admin overhead and scheduling errors.
- Common outcomes: **double bookings** and **no-shows**.
- Staff time gets consumed by reschedules/cancellations.

---

# Why Existing Tools Fall Short (Hypothesis)

- General platforms support “resources” and “padding/cleanup time”, but:
- Setup can be complex for 2–5 staff operations.
- Recovery workflows need **resource-first defaults** and clearer constraints.
- The wedge is **fast, correct, recovery-studio-native scheduling**.

<div class="muted">
Evidence (examples): Vagaro resources + cleanup time docs (support.vagaro.com); WellnessLiving padding time docs (help.wellnessliving.com).
</div>

---

# Our Solution

**Wellness Booking** is a B2B SaaS booking system optimized for recovery studios:

- Client self-serve: **book / reschedule / cancel**
- Availability that is **resource-aware**
- Automatic **prep-time buffer blocking** per resource
- Reliable **SMS + email reminders** (to reduce no-shows)

---

# MVP (What We Build First)

- Resource-based availability
- Booking lifecycle (create / reschedule / cancel)
- Per-resource prep-time buffers (default 15 min; configurable 5–30)
- Reminders (24h SMS+email; optional 1h SMS)
- Explicitly out of scope: payments/prepay + enterprise multi-location

---

# Product Demo (Prototype)

- Mobile-first client booking + desktop-friendly staff settings
- Validates resource conflicts, buffer logic, and reschedule/cancel outcomes
- **Insert screenshot(s) or v0 link here**

<div class="muted">
Prototype prompt and design requirements are documented in the project artifacts.
</div>

---

# Pilot Target (Validation-First Wedge)

Initial focus: **Austin, Nashville, Miami**.

- If you run a recovery studio with multiple rooms/equipment, this pilot is a strong fit.
- We start in Austin, Nashville, Miami to learn fast with a narrow wedge.
- Directory proxy suggests **32** venues across the 3 cities (conservative proxy).
- This is context for the wedge, not a claim of full market size.

<div class="muted">
Sources: SaunaFinder city pages (example: https://www.saunafinder.org/texas/austin/saunas/coldplunge). Conservative proxy, not a definitive count.
</div>

---

# Why Now

- Wellness services are large and growing (macro proxy).
- Clients increasingly expect self-serve booking + reminders.
- Studios want fewer admin tasks and fewer scheduling errors.

<div class="muted">
Source: Global Wellness Institute stats & projections (https://globalwellnessinstitute.org/press-room/statistics-and-facts/).
</div>

---

# Competitive Landscape (Reality Check)

- Incumbents already support resources + padding/cleanup (partial overlap)
- Differentiation must be UX + defaults + recovery-studio workflow fit
- Our focus: resource-first availability, buffer clarity, fast onboarding
- Validate gaps via hands-on testing and customer interviews

<div class="muted">
Sources (examples): Vagaro resources/cleanup docs (support.vagaro.com); WellnessLiving padding time doc (https://help.wellnessliving.com/en/articles/11116480-set-padding-time-for-an-appointment).
</div>

---

# Pricing (Post-Pilot)

- Target pricing hypothesis: **$29–$49/month per location**
- Simple subscription to reduce adoption friction
- Cost drivers (initial): SMS, email, hosting, support/onboarding.

---

# Go-to-Market (Initial Hypothesis)

- Geography wedge: Austin, Nashville, Miami
- Acquisition: direct outreach (Instagram DMs) + local recovery/wellness communities
- Onboarding: add resources → set buffers → set hours → go live
- Expand channels after repeatable onboarding + measurable outcomes

---

# Validation Plan (First 90 Days)

- 10–20 beta studios onboarded
- ≥100 bookings/month per studio
- ≥80% retention at 3 months
- 20% reduction in no-show rate vs baseline (measurement method TBD)

<div class="muted">
Supporting evidence (proxy): SMS reminders reduced non-attendance in an appointment context (PubMed RCT: https://pubmed.ncbi.nlm.nih.gov/32803820/).
</div>

---

# Pilot Offer

- Free during pilot (pricing finalized after outcomes are measured)
- White-glove setup: resources, buffers, hours, and rules configured together
- Dedicated feedback loop: weekly check-ins + rapid iteration on edge cases
- Clear “before vs after” measurement plan for no-shows and scheduling errors

---

# Risks & Mitigation

- Differentiation risk: buffers exist in incumbents
- ROI risk: studios may not perceive $29–$49/month value
- Product nuance: reminder + cancellation policies may require iteration
- Mitigation: validate edge cases via interviews and competitor hands-on testing
- Mitigation: quantify double-booking/no-show reduction to build an ROI narrative

---

# Milestones & Roadmap

Hypothesis timeline (dates TBD):
- 0–4 weeks: prototype validation with 2–3 studios
- 1–3 months: beta release, onboard 10–20 studios, iterate policies + buffer logic
- 3–6 months: add payments (if validated), reporting/ops insights

---

# Pilot Next Steps

- 30-minute onboarding call to map your current booking workflow
- Configure your resources/buffers/hours and run the pilot for 2–4 weeks
- Measure outcomes: no-shows + scheduling errors + time saved (baseline vs pilot)
- Provide feedback on 3–5 key edge cases; we iterate quickly
- If it works, convert to paid plan at the agreed pricing range
