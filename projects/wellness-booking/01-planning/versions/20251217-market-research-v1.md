# Market Research Notes: Wellness Booking

## Document Metadata
- **Project**: Wellness Booking
- **Baseline Date (for “current” references)**: 2025-12-17 (JST)
- **Version**: v1
- **Status**: Draft (initial web validation completed; sizing still TBD)

---

## 1) Research Goals

1. Validate the problem severity and frequency (double bookings, admin overhead) in small recovery studios.
2. Map competitors and substitutes in booking software for wellness businesses.
3. Estimate market opportunity (TAM/SAM/SOM) for a B2B booking SaaS for recovery studios in select US cities.
4. Validate willingness-to-pay for $29–$49/month in this segment.
5. Identify the most compelling wedge: resource-based prep-time blocking.

---

## 2) Known Inputs (from the user)

- Target: US small independent recovery studios (Austin, Nashville, Miami).
- Studio size: 2–5 staff, 20–40 sessions/day, 4–8 resources.
- Current workflow: Instagram DM + phone + spreadsheet.
- Observed pain: double-bookings a few times per month.
- MVP: availability, booking lifecycle, SMS+Email reminders, prep-time blocking.
- Pricing hypothesis: $29–$49/month subscription per location.
- Competitors:
  - Generic: Mindbody, Vagaro, WellnessLiving
  - Recovery-positioned: Wellyx
  - Chains with proprietary systems: SweatHouz, Framework

---

## 3) Research Questions (to answer with web sources)

### Market sizing
- How many recovery studios exist in the US? In the three target cities?
- Are there public counts or proxy indicators (directories, memberships, franchise growth, etc.)?
- What is the size/growth of the broader wellness services market (as a proxy)?

### Customer behavior
- Evidence of booking behavior and channel preference (self-serve booking expectations, reminder effectiveness).
- No-show rates in wellness services and impact of reminders or deposits.

### Competitive landscape
- What do Mindbody/Vagaro/WellnessLiving offer for:
  - Resource/equipment scheduling
  - Buffer/cleanup times
  - Reminder customization
  - Policies (cancellation/no-show)
- What does Wellyx claim specifically for recovery studios?
- What do SweatHouz/Framework describe about their booking experience and operational systems?

### Differentiation validation
- Is “prep-time blocking per resource” a real gap in current tools for small studios?
- What alternative “wedge” could be stronger (e.g., policy enforcement, memberships, packages, protocol templates)?

---

## 4) Planned Sources

Planned sources include:
- Competitor product pages and documentation
- Industry reports (wellness economy, fitness/wellness services software)
- Public directories and databases (as proxies for counts)
- Articles and data on no-show reduction via reminders

---

## 5) Initial Web Findings (with sources)

### Macro context (proxy for wellness services demand)

The Global Wellness Institute (GWI) reports:
- “The global wellness economy grew by 7.9% from 2023-2024 and reached a new peak of $6.8 trillion in 2024.”  
  Source: https://globalwellnessinstitute.org/press-room/statistics-and-facts/
- “We project the global wellness economy will expand by 7.6% annually from 2024-2029 … expected to reach nearly $9.8 trillion in 2029.”  
  Source: https://globalwellnessinstitute.org/press-room/statistics-and-facts/

These data points support the thesis that wellness services broadly are large and growing. They do not, by themselves, size the recovery-studio segment; a bottom-up sizing is still required.

### Reminder effectiveness (evidence that reminders can reduce non-attendance)

Evidence exists in healthcare contexts that SMS reminders can reduce non-attendance for appointments, e.g.:
- “Short Message Service reminders reduce outpatient colonoscopy nonattendance rate: A randomized controlled study.”  
  Source: https://pubmed.ncbi.nlm.nih.gov/32803820/

While a recovery studio is not a clinical setting, this supports a general hypothesis that SMS reminders can reduce missed appointments. Additional evidence specific to wellness services should be gathered later.

### Competitor landscape (official sites)

Competitor / substitute products (official sites captured for reference):
- Mindbody: https://www.mindbodyonline.com/
- Vagaro: https://www.vagaro.com/
- WellnessLiving: https://www.wellnessliving.com/
- Wellyx: https://wellyx.com/
- SweatHouz (example chain with proprietary systems; recovery-specific operator): https://sweathouz.com/
- Framework (site access blocked by ModSecurity at time of research): https://www.frameworkwellness.com/

---

## 5) Initial Hypotheses (Explicit Assumptions)

1. Recovery studios in target cities are growing fast enough to support new SaaS adoption.
2. Generic platforms are “too broad” and their recovery-specific scheduling support is insufficient for small studios.
3. Studios will pay $29–$49/month if the product demonstrably reduces scheduling errors and no-shows.
4. Resource readiness/turnaround buffers are a frequent operational constraint and a clear wedge.

These hypotheses must be validated with web research and (ideally) customer interviews.

---

## 6) Market Sizing Plan (TAM/SAM/SOM) — Still TBD

### Bottom-up sizing (recommended for this niche)

To estimate initial SAM/SOM for the first wedge markets (Austin, Nashville, Miami):
1. Estimate the number of small independent recovery studios per city (data source TBD).
2. Multiply by realistic adoption rate for the first 12–24 months.
3. Multiply by ARPA (assume $29–$49/month; use a midpoint for modeling).

**Data needed**:
- Counts of recovery studios per target city (via directories, review sites, industry lists).
- Typical booking volume per studio and tolerance for software spend.

### Unit economics sanity check (from user targets)

If the product onboards 10–20 beta studios and charges $29–$49/month:
- Monthly recurring revenue (MRR) range: **$290–$980**
- MRR midpoint example (15 studios × $39): **$585**

These are early validation numbers; they do not indicate long-term market size.
