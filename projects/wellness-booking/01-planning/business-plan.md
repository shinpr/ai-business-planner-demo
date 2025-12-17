# Business Plan: Wellness Booking (B2B SaaS for Recovery Studios)

## Document Metadata
- **Project**: Wellness Booking
- **Type**: Business Plan
- **Version**: v2 (revised after review)
- **Baseline Date (for “current” references)**: 2025-12-17 (JST)
- **Primary Target Market**: US (Austin, Nashville, Miami)

---

## 1) Executive Summary

Wellness Booking is a B2B SaaS booking system purpose-built for small, independent recovery studios in the US. Many studios currently accept reservations via Instagram DM and phone calls, then manually reconcile schedules in spreadsheets. This creates operational friction and leads to recurring double-bookings (reported: a few times per month).

The MVP focuses on a narrow, high-impact scope:
- Availability display
- Booking creation / reschedule / cancellation
- Automated reminders (SMS + Email)

The core differentiation is studio-equipment scheduling that automatically blocks “prep time” (cool-down, cleaning, turnaround) per resource (e.g., sauna rooms and cold plunge units). This addresses a key constraint in recovery operations where readiness time matters as much as the session itself.

Initial pricing hypothesis: **$29–$49 per month per location**, simple subscription. Payments/prepay is TBD for MVP.

Success targets (first 3 months):
- 10–20 beta studios
- ≥100 bookings/month per studio
- ≥80% retention at 3 months
- 20% reduction in no-show rate vs baseline

---

## 2) Problem & Solution

### Problem (as stated by the user)
Recovery studios are increasingly popular in certain US cities and often run on lightweight operations (2–5 staff, 4–8 rooms/equipment, 20–40 sessions/day). Many handle bookings via Instagram DM and phone, then track them in a spreadsheet. This workflow causes:
- Double-booking risk (observed: monthly)
- Manual effort to confirm, reschedule, and cancel
- Inconsistent reminder delivery and higher no-show risk

### Why now (hypothesis)
- Recovery studios are increasing in specific US markets (Austin, Nashville, Miami).
- Customer expectations for self-serve booking and reminders are rising.

Supporting macro context (proxy): The Global Wellness Institute reports the global wellness economy reached **$6.8T in 2024** and projects growth to nearly **$9.8T by 2029**.  
Source: https://globalwellnessinstitute.org/press-room/statistics-and-facts/

**Assumption**: These macro trends translate into growth and technology adoption in the recovery-studio niche in the initial target cities. (Still requires niche validation.)

### Solution (MVP)
A booking system optimized for equipment/room resources used in recovery studios:
- Customers see real-time availability per studio resource
- Customers book, reschedule, and cancel without staff intervention (within studio rules)
- Reminders reduce no-shows via SMS + Email
- Automatic “prep-time blocking” prevents bookings too close together for readiness/cleanup

---

## 3) Target Market & Personas

### Market Segment
**Small, independent recovery studios** in the US:
- 2–5 staff
- 20–40 sessions/day
- 4–8 resources (rooms/equipment)

Geography (initial): Austin, Nashville, Miami.

### Persona 1: Studio Owner / Operator
- **Goals**: Reduce scheduling chaos, minimize double bookings, professionalize operations, improve customer experience
- **Pain**: Manual booking intake + spreadsheet scheduling, errors and rework
- **Buying triggers**: Frequent double-booking incidents, growth in demand, staff overload

### Persona 2: Front Desk / Operations Staff
- **Goals**: Keep schedules accurate, handle changes quickly, keep resources ready between sessions
- **Pain**: Last-minute changes, managing prep/cleanup times, responding to DMs/calls all day

### Persona 3: End Customer (studio client)
- **Goals**: Quick self-serve booking, clear availability, easy changes, timely reminders
- **Pain**: Waiting for DM responses, uncertainty about availability, forgotten appointments

### Market Size (initial approach)
Market sizing is still uncertain for this niche, so this plan uses a transparent bottom-up model with explicit assumptions.

Two approaches will be used:
- **Bottom-up (primary)**: Estimate number of target studios in the initial cities × realistic adoption rate × subscription price.
- **Top-down (secondary/proxy)**: Use broader wellness booking software market estimates and narrow to “recovery studios” with clear assumptions.

**Directory floor (conservative proxy)**: SaunaFinder “Cold Plunge Saunas” pages list (Austin 16, Nashville 9, Miami 7) → 32 total across the three cities.  
Source: https://www.saunafinder.org/texas/austin/saunas/coldplunge

**Important limitation**: This proxy likely undercounts the true recovery-studio universe and may miss studios not categorized as “cold plunge saunas”.

#### Bottom-up SAM/SOM (3 cities only; scenario model)
Assumptions (explicit):
- ARPA midpoint: **$39/month/location** (midpoint of $29–$49)
- Billing period: 12 months
- City studio counts are modeled as scenarios using a coverage multiplier on the directory floor

Scenario inputs:
- **Low**: 32 locations (directory floor)
- **Mid**: 96 locations (3× directory floor)
- **High**: 320 locations (10× directory floor)

SAM (Annual, 3 cities) = `Locations × $39 × 12`
- Low: **$14,976/year**
- Mid: **$44,928/year**
- High: **$149,760/year**

SOM (Annual, 3 cities) = `SAM × Adoption rate`
- At 10% adoption: **$1,497 / $4,492 / $14,976** (Low/Mid/High)
- At 25% adoption: **$3,744 / $11,232 / $37,440** (Low/Mid/High)
- At 40% adoption: **$5,990 / $17,971 / $59,904** (Low/Mid/High)

This model is intentionally narrow (3 cities only) and is a validation-first wedge, not a full US TAM claim.

---

## 4) MVP Definition & Core Features

### Core Hypothesis (to validate)
If recovery studios can enforce resource-based availability with automatic prep-time blocking and reliable reminders, then operational errors (double bookings) and no-shows decrease enough to justify a $29–$49/month subscription.

Supporting evidence (general): SMS reminders have been shown to reduce appointment non-attendance in healthcare contexts (RCT example).  
Source: https://pubmed.ncbi.nlm.nih.gov/32803820/

### MVP Scope (Must Have)
1. **Availability display**
   - Show open slots for each resource (e.g., sauna room 1/2/3; cold plunge 1/2)
2. **Booking lifecycle**
   - Create booking
   - Reschedule booking
   - Cancel booking (studio rules TBD)
3. **Automated reminders**
   - SMS + Email reminders
   - Basic templates, scheduling rules TBD
4. **Prep-time blocking (differentiator)**
   - Configurable buffer per resource after each session (and/or before)
   - Prevent booking conflicts across turnaround windows

### Explicit TBD / Out of Scope (for MVP)
- Payments / prepay: **TBD**
- Complex staff assignment / staffing schedules (not primary; staff is assumed always present)
- Deep protocol management (e.g., contrast therapy protocols): **TBD**
- Multi-location enterprise features: out of MVP
- Marketplace discovery/consumer app: out of scope (B2B SaaS only)

---

## 5) Product Core Value (Value Proposition)

### Value Proposition Statement (draft)
**For** small independent recovery studio owners in the US  
**Who** currently manage bookings through Instagram DMs/phone plus spreadsheets and suffer double-bookings  
**Wellness Booking** **is a** resource-based booking SaaS  
**That** prevents scheduling errors and reduces no-shows through automated reminders and resource prep-time blocking  
**Unlike** generic wellness booking platforms optimized for broad use cases  
**We** deliver studio-specific scheduling logic that matches recovery operations (equipment readiness and turnaround).

### Customer Jobs / Pains / Gains (summary)
- **Jobs**: accept bookings, manage schedule changes, keep resources ready, reduce missed appointments
- **Pains**: double-bookings, manual coordination, inconsistent reminders, resource turnaround constraints
- **Gains**: fewer errors, less admin time, smoother customer experience, improved utilization

---

## 6) Competitive Analysis & Differentiation

### Indirect / Generic Platforms (user-provided)
- Mindbody, Vagaro, WellnessLiving
  - Strength: high functionality and ecosystem
  - Weakness (hypothesis): not optimized for recovery-studio specifics (session timing, prep/turnaround, protocol needs)

Official sites (for reference):
- https://www.mindbodyonline.com/
- https://www.vagaro.com/
- https://www.wellnessliving.com/

Observed (partial, from accessible official help docs):
- Vagaro supports “Resources” (room/equipment) assignment and “Cleanup Time” added to services (prep/turnaround proxy).  
  Sources:
  - https://support.vagaro.com/hc/en-us/articles/204347960-Add-Resources-to-Services-and-Classes
  - https://support.vagaro.com/hc/en-us/articles/30065634686363-Add-Cleanup-Time-to-Services-and-Service-Bundles
- WellnessLiving help center includes appointment “padding time” and “processing time” articles (granularity/usability TBD).  
  Sources:
  - https://help.wellnessliving.com/en/articles/11116480-set-padding-time-for-an-appointment
  - https://help.wellnessliving.com/en/articles/10346862-set-processing-time-for-appointments
- Mindbody support URLs indicate buffers, prep/finish time, and rooms/resources, but full article bodies could not be retrieved in this environment (manual validation required).  
  Sources:
  - https://support.mindbodyonline.com/s/article/203269783-How-can-I-add-a-buffer-time-between-Appointments?language=en_US
  - https://support.mindbodyonline.com/s/article/203253713-Appointments-with-prep-and-finish-time?language=en_US
  - https://support.mindbodyonline.com/s/article/203254103-Rooms-and-resources?language=en_US

### “Recovery-friendly” positioning (user-provided)
- Wellyx
  - Strength: claims support for wellness businesses
  - Evidence: markets online bookings, scheduling, reminders, and service booking that can be facility/asset/staff-based; includes “sauna with limited capacity” as an example use case (marketing claims).
  - Weakness (hypothesis): broad positioning across many business types may reduce depth of recovery-specific operational defaults

Sources:
- https://wellyx.com/features/online-bookings/
- https://wellyx.com/features/service-booking/

### Enterprise / Chain proprietary systems (user-provided)
- SweatHouz, Framework
  - Interpretation: Chains invest in proprietary systems, suggesting generic tools do not fully satisfy needs.

Official sites (for reference):
- https://sweathouz.com/
- https://www.frameworkwellness.com/ (access blocked by ModSecurity at time of research)

### Differentiation (MVP-level)
- Resource-based scheduling built around equipment readiness and turnaround constraints
- Minimal, fast-to-adopt workflow for small studios that are currently DM/phone/spreadsheet-driven

**Competitive reality check**: Many general platforms already offer some combination of resources + padding/cleanup time. For example:
- Vagaro: resources and cleanup time are explicitly supported in official docs (sources above).
- WellnessLiving: padding time reserves time before/after an appointment and can reserve associated assets; padding time is not visible to clients (source above).

Therefore, the wedge is not “buffers exist”, but rather:
- **Recovery-studio-first defaults** (contrast therapy flows, session templates, conservative turnaround assumptions)
- **Multi-resource scheduling** that feels natural for recovery operations (e.g., sauna + cold plunge + cleanup rules) without complex configuration
- **Fast onboarding** and “no-bloat” UX for 2–5 staff studios
- **Clear ROI narrative** tied to fewer scheduling errors and measurable no-show reduction

**Assumption**: The “prep-time blocking per resource” is both (a) meaningful and (b) insufficiently served by existing tools for the target segment. (To be validated via research + customer interviews.)

---

## 7) Business Model

### Revenue Streams
- Monthly subscription per location: **$29–$49/month**

### Pricing Strategy (hypothesis)
- Simple tiering (e.g., based on number of resources or monthly bookings) is possible later.
- MVP keeps pricing simple to reduce friction.

### Cost Structure (initial)
TBD pending product/tech choices. Expected cost drivers:
- SMS delivery costs
- Email delivery costs
- Hosting/infra
- Customer support and onboarding

---

## 8) Go-to-Market (GTM) Strategy

### Initial target cities
Austin, Nashville, Miami.

### Acquisition channels
Initial hypothesis (placeholder, per user input):
- Direct outreach via Instagram DMs to studio owners/operators
- Industry events and local communities (recovery / wellness)

### Onboarding model (hypothesis)
Self-serve onboarding with lightweight setup:
- Add resources (rooms/equipment)
- Define session length(s) and prep buffers
- Set studio hours and rules

---

## 9) KPIs & Success Metrics

### Beta traction
- 10–20 studios onboarded (first 3 months)

### Usage
- ≥100 monthly bookings per studio

### Retention
- ≥80% retained at 3 months

### Outcome improvement
- 20% reduction in no-show rate vs baseline
- Reduced double bookings (target: near-zero; measurement method TBD)

---

## 10) Milestones & Roadmap

All dates are TBD (no timeline provided yet).

### 0–4 weeks (hypothesis)
- Prototype and validate core flows with 2–3 studios

### 1–3 months
- Beta release and onboarding for 10–20 studios
- Iterate on reminder timing, cancellation rules, and buffer logic

### 3–6 months
- Add payments (if validated)
- Add reporting and operational insights

---

## 11) Financial Projections (TBD)

Not enough inputs were provided to build credible projections. Initial model will be built after:
- Confirming acquisition channel assumptions
- Estimating churn and growth rates
- Estimating variable costs (SMS) and support costs

Sanity check using current user targets:
- 10–20 studios × $29–$49/month → **$290–$980 MRR**

Additional SAM proxy (3 cities, directory-based; conservative):
- 32 locations × $39 × 12 → **$14,976/year** (see market research notes for limitations)

---

## 12) Operations Plan (TBD)

Areas to define:
- Customer support processes
- Billing and subscription management
- Compliance considerations (e.g., consent for SMS)

---

## 13) Team & Organization (TBD)

Not specified yet.

---

## 14) Risk Analysis (Initial)

### Market risks
- Studios choose established platforms despite specialization
- Studios do not see enough ROI at $29–$49/month

### Product risks
- Buffer logic alone may not be enough differentiation
- Reminders may require nuanced policies to reduce no-shows

### Competitive risks
- Existing platforms already support some resource/padding/cleanup concepts, making differentiation harder
- Niche competitors specialize quickly

### Mitigation (initial)
- Validate most painful scheduling edge cases with interviews
- Quantify reduction in double bookings/no-shows for ROI narrative
- Focus on fastest onboarding for small studios

---

## 15) Future Product Vision (1–3 years, TBD)

Potential expansion areas (not committed):
- Protocol templates for contrast therapy and session types
- Advanced no-show prevention (deposits, policies, waitlists)
- Customer packages/memberships (if business model requires)
