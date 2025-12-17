# Product Requirements: Wellness Booking (MVP)

## Document Metadata
- **Project**: Wellness Booking
- **Type**: Requirements
- **Version**: v1 (draft)
- **Baseline Date (for “current” references)**: 2025-12-17 (JST)
- **Prerequisite**: Business plan approved
  - Source: `projects/wellness-booking/01-planning/business-plan.md`
- **Core value reference**: `projects/wellness-booking/02-requirements/core-value.md`

---

## 1) Core Value Definition

### 1.1 One-Sentence Core Value
Reduce scheduling errors and no-shows for small recovery studios by enabling self-serve bookings with resource-aware availability and automatic prep-time blocking, plus reliable reminders.

### 1.2 Target Customer and Users
- **Buyer**: studio owner/operator (small independent recovery studios)
- **Primary internal users**: owner/operator, front desk/ops staff
- **End user**: studio client (customer)

### 1.3 Value Proposition (traceability)
The MVP must deliver:
- Self-serve booking lifecycle (book/reschedule/cancel)
- Resource-aware availability display
- Prep-time blocking per resource
- Automated reminders (SMS + email)

---

## 2) MVP Scope

### 2.1 MVP Hypothesis
If studios can enforce resource-based availability with automatic prep-time blocking and reliable reminders, then double bookings and no-shows decrease enough to justify a $29–$49/month subscription.

### 2.2 In Scope (MVP Must Deliver)
1. Availability display per resource
2. Booking lifecycle (create / reschedule / cancel)
3. Automated reminders (SMS + email)
4. Prep-time blocking per resource (differentiator)

### 2.3 Out of Scope / Explicit TBD
- Payments / prepay: **TBD**
- Reminder templates/content: **TBD**
- Deep protocol management (e.g., contrast therapy protocols): **TBD**
- Multi-location enterprise features: out of MVP
- Marketplace discovery / consumer app: out of scope (B2B SaaS only)

---

## 3) Feature Prioritization (MoSCoW)

### 3.1 Must Have
- Resource-based availability display
- Booking creation
- Booking reschedule
- Booking cancellation
- Prep-time blocking per resource
- Automated reminders via SMS and email
- Studio configuration (minimum required to make availability correct):
  - Business hours (default: 6:00 AM–10:00 PM, 7 days/week)
  - Session length options (default: 60 minutes; optional: 30 minutes, 90 minutes)
  - Resources list (e.g., sauna rooms, cold plunge units)
  - Prep-time (buffer) rules per resource (default: 15 minutes; configurable 5–30 minutes)
  - Cancellation policy (free until 24 hours before; after that treated as no-show)

### 3.2 Should Have
- Basic reminder configuration (timing, channels on/off)
- Basic reporting for operations (e.g., booking counts) (**TBD**)

### 3.3 Could Have
- Waitlist (**TBD**)
- Deposits / no-show prevention policies (**TBD**)
- Packages / memberships (**TBD**)

### 3.4 Won’t Have (MVP)
- Multi-location enterprise management
- Complex staffing schedules (beyond selecting/associating staff if needed)
- Consumer marketplace/discovery app

---

## 4) Personas (from business plan)

### 4.1 Studio Owner / Operator
- Goals: reduce scheduling chaos, minimize double bookings, professionalize operations, improve customer experience
- Pains: manual booking intake + spreadsheet scheduling, errors and rework

### 4.2 Front Desk / Operations Staff
- Goals: keep schedules accurate, handle changes quickly, keep resources ready between sessions
- Pains: last-minute changes, managing prep/cleanup times, responding to DMs/calls all day

### 4.3 End Customer (Studio Client)
- Goals: quick self-serve booking, clear availability, easy changes, timely reminders
- Pains: waiting for DM responses, uncertainty about availability, forgotten appointments

---

## 5) User Stories (with acceptance criteria)

### 5.1 Booking and Availability (Client)
1) **As a client, I want to see available time slots for each resource so that I can book without waiting for staff.**
- Acceptance criteria:
  - Availability is shown per resource (e.g., sauna room 1/2/3, cold plunge 1/2).
  - Unavailable slots are not bookable.

2) **As a client, I want to create a booking so that I can reserve a session.**
- Acceptance criteria:
  - A booking can be created for a selected resource and time.
  - Double booking the same resource/time is prevented.
  - Client provides required fields: name, email, phone number.

3) **As a client, I want to reschedule my booking so that I can change my time without calling the studio.**
- Acceptance criteria:
  - A booking can be moved to another available slot.
  - If the new slot conflicts with prep-time blocking rules, reschedule is rejected.

4) **As a client, I want to cancel my booking so that I can free the slot if I can’t attend.**
- Acceptance criteria:
  - A booking can be canceled.
  - Cancellation rules are enforced:
    - Free cancellation until 24 hours before the booking start time
    - After that cutoff, the booking is treated as a no-show

### 5.2 Operational Scheduling (Studio)
5) **As studio staff, I want prep-time buffers applied per resource so that resources aren’t overbooked back-to-back.**
- Acceptance criteria:
  - A configurable buffer exists after sessions per resource (minimum requirement).
  - Availability calculation respects buffers and prevents conflicting bookings.
  - Default and suggested ranges are supported:
    - Sauna: 10–15 minutes (default: 15)
    - Cold plunge: 15–20 minutes (default: 15)
  - Configurable range: 5–30 minutes per resource.

### 5.3 Reminders (Studio + Client)
6) **As studio staff, I want automated reminders sent by SMS and email so that no-shows decrease.**
- Acceptance criteria:
  - Default reminders are sent 24 hours before via SMS + email.
  - Optional reminder 1 hour before via SMS only (can be toggled on/off).
  - Both SMS and email are supported.

---

## 6) Functional Requirements

### 6.1 Availability Display
- Display available slots per resource.
- Availability must reflect:
  - Existing bookings
  - Prep-time buffers per resource
  - Studio hours / scheduling rules

### 6.1.1 Studio Scheduling Defaults (MVP)
- Business hours default: **6:00 AM–10:00 PM**
- Open days default: **7 days/week**
- Session length options:
  - Default: **60 minutes**
  - Optional: **30 minutes**, **90 minutes**
- Booking time increment/granularity: **TBD** (not specified yet)

### 6.2 Booking Lifecycle
- Create booking for a specific resource and time.
- Reschedule booking to a new time/resource if available.
- Cancel booking.
- Maintain booking status (e.g., scheduled/rescheduled/canceled) (**TBD** exact statuses).

### 6.2.1 Required Client Information (MVP)
The booking flow must require:
- Name (required)
- Email (required; confirmation + reminders)
- Phone number (required; SMS reminders; US market expectation)

### 6.3 Prep-Time Blocking (Per Resource)
- Support configurable buffer rules per resource:
  - After-session buffer (minimum requirement)
  - Before-session buffer (**TBD** if needed)
- Enforce buffers in:
  - Availability display
  - Booking creation
  - Rescheduling

### 6.3.1 Prep-Time Defaults by Resource Type (MVP)
- Default buffer: **15 minutes** per resource
- Configurable range: **5–30 minutes** per resource
- Suggested ranges (operational guidance):
  - Sauna: **10–15 minutes**
  - Cold plunge: **15–20 minutes** (water temperature recovery)

### 6.4 Automated Reminders
- Send reminders via SMS and email for scheduled bookings.
- Reminder schedule/timing rules (MVP):
  - Default: **24 hours before** via SMS + email
  - Optional: **1 hour before** via SMS only (toggle)
- Reminder content/templates: **TBD**

### 6.5 Cancellation Policy (MVP)
- Free cancellation until **24 hours** before the booking start time.
- After the cutoff:
  - Treat as **no-show** (payments/fees are out of scope for MVP, but the status should reflect it).

---

## 7) Non-Functional Requirements (NFRs)

### 7.1 Usability
- Must support self-serve booking without staff involvement for the happy path.

### 7.2 Accessibility
- **TBD** (accessibility requirements not specified yet).

### 7.3 Security and Privacy
- Must handle phone numbers and email addresses for reminders.
- Specific compliance requirements (consent, opt-out, etc.): **TBD**

### 7.4 Reliability
- Prevent double booking of the same resource/time.

### 7.5 Performance
- **TBD** (performance targets not specified yet).

---

## 8) Technical Requirements (High-Level)

### 8.1 Platform
- **TBD** (web vs mobile vs both not specified yet).

### 8.2 Integrations
- SMS provider: **TBD**
- Email provider: **TBD**

### 8.3 Data Requirements (Conceptual)
Conceptual entities needed for the MVP:
- Studio
- Resource (room/equipment)
- Booking
- Client contact (email/phone)

Detailed schema is out of scope for this requirements phase (prototype-first).

---

## 9) Constraints and Assumptions

### 9.1 Constraints
- MVP is a prototype-first scope; production implementation is out of scope for this workflow.
- Must remain focused on the small studio segment (2–5 staff, DM/phone/spreadsheet workflows).

### 9.2 Assumptions (from business plan)
- Studios experience recurring double-bookings and admin overhead.
- Studios will pay $29–$49/month if the product reduces errors and no-shows measurably.
- Prep-time blocking per resource is operationally meaningful in recovery studios.

---

## 10) Validation Approach

### 10.1 Success Metrics (from business plan)
- 10–20 beta studios in first 3 months
- ≥100 bookings/month per studio
- ≥80% retention at 3 months
- 20% reduction in no-show rate vs baseline (**TBD** measurement method)
- Reduced double bookings (target: near-zero; **TBD** measurement method)

### 10.2 MVP Validation Plan (prototype stage)
- Validate core scheduling flow with 2–3 studios:
  - Can they configure resources and buffers quickly?
  - Does availability match operational reality?
  - Do reschedule/cancel flows reduce staff workload?
- Validate reminder usefulness:
  - Confirm preferred channels (SMS vs email) and acceptable timing rules (**TBD**)
