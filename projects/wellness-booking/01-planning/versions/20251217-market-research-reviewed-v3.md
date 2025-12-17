# Market Research Notes: Wellness Booking

## Document Metadata
- **Project**: Wellness Booking
- **Baseline Date (for “current” references)**: 2025-12-17 (JST)
- **Version**: v2
- **Status**: Draft (additional competitor validation added; sizing still TBD)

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

### Competitive feature checks (evidence that “buffers + resources” exist in general platforms)

#### WellnessLiving: padding time reserves time and assets (official help center)
WellnessLiving explicitly describes “padding time” as reserving time before and/or after an appointment for “preparation, clean up, administrative tasks, or other purposes”, and notes:
- Padding time “isn’t visible to clients when booking.”
- “Any assets that are associated with an appointment will be reserved by that appointment’s padding time and therefore can’t be booked elsewhere.”

Source: https://help.wellnessliving.com/en/articles/11116480-set-padding-time-for-an-appointment

Implication: A recovery-studio wedge cannot rely solely on the existence of padding/buffer; it must focus on usability, defaults, and multi-resource workflows.

#### Wellyx: booking + reminders + asset/facility/staff-based service selection (official feature pages)
Wellyx markets booking and scheduling features that are adjacent to recovery-studio needs, including:
- “Let your customers view and reserve upcoming classes, as well as book and manage their appointments from anywhere.”
- “Wellyx supports recurring bookings… Customers receive reminders and confirmations for every session.”
- “Multi-service booking… Facility-based services… Asset-based services… Staff-based services…”
- “Reduce scheduling errors and double bookings.” (marketing claim)

Sources:
- https://wellyx.com/features/online-bookings/
- https://wellyx.com/features/service-booking/

---

## 6) Market Sizing (TAM/SAM/SOM) — Initial Estimate (Directory-based)

### Important limitation

Google Maps and Yelp listings could not be programmatically accessed from this environment due to bot protection / JavaScript requirements (e.g., Yelp displays a “Please enable JS…” interstitial). As a result, the initial city-level counts below use an **industry directory proxy** and should be treated as a **conservative / partial** view.

Additional limitation: Search-engine based discovery (DuckDuckGo HTML endpoint) triggered bot challenges in this environment, so this research leaned on direct access to known official sources rather than broad SERP crawling.

### City-level “recovery studio” proxy: SaunaFinder cold plunge saunas

SaunaFinder provides city-level pages for “Cold Plunge Saunas” with an explicit “N Found” count in the page title:
- Austin, TX: “Cold Plunge Saunas in Austin, TX (16 Found)”  
  Source: https://www.saunafinder.org/texas/austin/saunas/coldplunge
- Nashville, TN: “Cold Plunge Saunas in Nashville, TN (9 Found)”  
  Source: https://www.saunafinder.org/tn/nashville/saunas/coldplunge
- Miami, FL: “Cold Plunge Saunas in Miami, FL (7 Found)”  
  Source: https://www.saunafinder.org/fl/miami/saunas/coldplunge

**3-city total (directory count)**: 16 + 9 + 7 = **32** places.

Interpretation:
- This is a **proxy** for the presence of contrast-therapy / recovery-style venues and is not a definitive count of “recovery studios”.
- Directory coverage is unknown; true counts are likely higher.

### SAM estimate (3 cities)

Using the user’s pricing midpoint **$39/month/location**:
- **Annual SAM (3-city proxy)** = 32 × $39 × 12 = **$14,976/year**

Because this is likely an undercount, the SAM should be modeled as a scenario range:
- **3× directory coverage**: 96 locations → **$44,928/year**
- **10× directory coverage**: 320 locations → **$149,760/year**

### TAM (US) and concentration (heuristic)

User hypothesis: US has **“a few thousand”** target studios.

If US has 2,000–5,000 target studios, and the three cities have ~32 (directory proxy):
- Concentration range: **0.6%–1.6%**

This is a directional “sense check” only; a more credible TAM/SAM/SOM requires:
- Manual counts from Google Maps for standard queries, or
- A reliable places dataset/API, plus a clear operational definition of “recovery studio”.

---

## 7) Competitive Feature Gap Checks (Prep / Buffer / Turnaround)

### Vagaro (official help center evidence)

**Resources (room/equipment)**
- Vagaro defines a “Resource” as a room/space/furniture/tool required for a service, and states it can be assigned automatically and changed as needed.  
  Source: https://support.vagaro.com/hc/en-us/articles/204347960-Add-Resources-to-Services-and-Classes

**Cleanup time (prep/turnaround proxy)**
- Vagaro supports adding “cleanup time” to services, with notes about prep for the next service and preferences for how cleanup is applied in back-to-back bookings.  
  Source: https://support.vagaro.com/hc/en-us/articles/30065634686363-Add-Cleanup-Time-to-Services-and-Service-Bundles

**Online appointment rules**
- Vagaro references “Cleanup Time Preferences” and other timing controls in online appointment rules.  
  Source: https://support.vagaro.com/hc/en-us/articles/204347060-Configure-Your-Online-Appointment-Rules

**Gap assessment vs Wellness Booking**
- Vagaro’s evidence supports (a) resource assignment and (b) cleanup time attached to services.
- Wellness Booking’s wedge is **resource-specific** prep-time blocking optimized for recovery equipment workflows. If Vagaro requires workarounds (e.g., per-resource services, manual adjustments, limited multi-resource selection), this creates an opportunity. This must be validated with hands-on testing and/or customer interviews.

### WellnessLiving (official help center evidence)

WellnessLiving explicitly documents appointment padding and processing controls. For example, its “padding time” article states padding time can reserve time before/after appointments for preparation/cleanup, is not visible to clients, and reserves associated assets during the padded time window.  
Source: https://help.wellnessliving.com/en/articles/11116480-set-padding-time-for-an-appointment

It also documents “processing time” separately.  
Source: https://help.wellnessliving.com/en/articles/10346862-set-processing-time-for-appointments

Granularity (per resource vs global) and usability still require hands-on validation, but the existence of buffer concepts is confirmed.

### Mindbody (official support URLs identified; content not accessible here)

Mindbody’s official support domain contains relevant article URLs suggesting:
- Buffer time between appointments
- Prep and finish time
- Rooms and resources  
Sources:
- https://support.mindbodyonline.com/s/article/203269783-How-can-I-add-a-buffer-time-between-Appointments?language=en_US
- https://support.mindbodyonline.com/s/article/203253713-Appointments-with-prep-and-finish-time?language=en_US
- https://support.mindbodyonline.com/s/article/203254103-Rooms-and-resources?language=en_US

However, the article bodies could not be programmatically retrieved in this environment (JS/bot protection). A manual check is required to confirm configuration granularity and usability.

### Wellyx (official feature pages; marketing claims)

Wellyx markets an “online bookings” experience that supports booking and appointment management, and positions “sauna with limited capacity” as an example of a service requiring reliable booking.  
Source: https://wellyx.com/features/online-bookings/

Its “service booking” page claims multi-service booking (facility-based, asset-based, staff-based), recurring bookings and payments, reminders/confirmations, and reduced scheduling errors/double bookings (marketing claim).  
Source: https://wellyx.com/features/service-booking/

Implication: A recovery-studio-first product must differentiate on domain-specific workflow fit and simplicity, not only “booking exists”.

---

## 8) Initial Hypotheses (Explicit Assumptions)

1. Recovery studios in target cities are growing fast enough to support new SaaS adoption.
2. Generic platforms are “too broad” and their recovery-specific scheduling support is insufficient for small studios.
3. Studios will pay $29–$49/month if the product demonstrably reduces scheduling errors and no-shows.
4. Resource readiness/turnaround buffers are a frequent operational constraint and a clear wedge.

These hypotheses must be validated with web research and (ideally) customer interviews.

---

## 9) Market Sizing Plan (Next Steps)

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
