# UI Concept: Wellness Booking (Prototype)

## Document Metadata
- **Project**: Wellness Booking
- **Type**: UI Concept
- **Version**: v1 (draft)
- **Baseline Date (for “current” references)**: 2025-12-17 (JST)
- **Source requirements**: `projects/wellness-booking/02-requirements/requirements.md`

---

## 1) Information Architecture

### Client-facing
- Resource availability
- Book
- Manage booking (view / reschedule / cancel)

### Staff/owner-facing (MVP configuration)
- Studio settings
  - Business hours (default 6:00 AM–10:00 PM, 7 days/week)
  - Session lengths (60 default; 30/90 optional)
  - Resources list
  - Prep-time per resource (default 15; configurable 5–30; suggested ranges by resource type)
  - Reminder schedule (24h default; optional 1h SMS)
  - Cancellation policy (free until 24h; after treated as no-show)

---

## 2) Key Screens (MVP)

### 2.1 Client: Availability (by resource)
Purpose: choose a resource, date, and time slot.

Elements:
- Resource selector (e.g., “Sauna Room 1”, “Cold Plunge 1”)
- Date picker (calendar)
- Time-slot list
  - Available slots: selectable
  - Unavailable slots: disabled (with reason, e.g., “Booked” or “Buffer time”)
- Summary strip: session length + cancellation policy snippet

Time-slot rules:
- Booking increment: **30 minutes**
- Session length options: 30 / 60 / 90 minutes (default 60)

### 2.2 Client: Booking Form
Purpose: capture required client information and confirm.

Fields (required):
- Name
- Email
- Phone number

Elements:
- Selected resource + time summary
- Reminder policy summary:
  - Default: 24 hours before via SMS + email
  - Optional: 1 hour before via SMS (toggle)
- Confirm button

### 2.3 Client: Booking Confirmation
Purpose: confirm success and set expectations.

Elements:
- Confirmation status
- Booking details
- “Manage booking” actions (reschedule/cancel)
- Reminder schedule summary
- Cancellation cutoff timestamp (computed from booking start time)

### 2.4 Client: Manage Booking
Purpose: reschedule or cancel.

Elements:
- Booking details and status
- Reschedule action → returns to availability with constraints
- Cancel action:
  - If > 24h before: allow cancellation
  - If ≤ 24h before: allow cancellation but mark as no-show (per requirements)

### 2.5 Staff/Owner: Studio Settings
Purpose: configure the minimum needed to make availability correct.

Sections:
- Business hours + open days
- Session length options
- Resources list and resource type (sauna vs cold plunge vs other)
- Prep-time per resource (5–30, default 15; suggested range guidance)
- Reminder toggles (24h always on by default; 1h SMS optional)
- Cancellation policy (24h cutoff)

---

## 3) Component Notes (prototype-level)

### 3.1 Resource-aware availability
The schedule view should emphasize:
- Which resource is selected
- Which time slots are blocked due to:
  - existing bookings
  - prep-time buffers

### 3.2 Error prevention copy (examples)
Use short, clear explanations:
- “Unavailable: booked”
- “Unavailable: prep-time buffer”
- “Cancellation is free until 24 hours before start time”

---

## 4) Open Design Decisions (needs user input)

Resolved (user-provided):
1. Brand personality: Calm + Premium + Minimal
2. Primary device: Mobile-first (client) / Desktop-friendly (staff)
3. Booking increment: 30 minutes

Still open (if you want to specify):
4. Primary color choice for CTAs (Deep teal `#1A5F5E` vs Sage green `#6B8E6B`)
