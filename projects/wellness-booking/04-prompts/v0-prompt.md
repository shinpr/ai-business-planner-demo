# Wellness Booking (B2B SaaS) — v0 Prototype Prompt (US English)

Build a mobile-first, responsive prototype UI for “Wellness Booking”: a booking system for small recovery studios that schedule by **resource** (rooms/equipment like sauna rooms and cold plunge units). The prototype must focus on UI/UX and client-side logic only (no real backend, no real SMS/email sending).

## Goal
- Enable clients to self-serve book/reschedule/cancel in under ~60 seconds on the happy path.
- Give staff confidence that availability respects **resource conflicts** and **prep-time buffers**.

## Prototype Constraints (critical)
- Frontend-only prototype: use in-memory state + `localStorage` for persistence.
- No authentication. Model “client” and “staff” views via a simple toggle in the UI.
- No real integrations (SMS/email). Simulate reminders by showing a “Scheduled reminders” section and logging events.
- Do not implement payments.

## Target Devices
- Mobile-first for client booking flows, desktop-friendly for staff settings.

## Visual Design (apply consistently)
- Brand personality: Calm + Premium + Minimal.
- Colors:
  - Primary (CTA): `#1A5F5E`
  - Secondary: `#6B8E6B`
  - Background: `#FAFAF8`
  - Text: `#2D2D2D`
  - Semantic (pick sensible matching tones): success (soft green), warning (warm amber), error/no-show (muted coral)
- Typography:
  - Use Inter if available (otherwise system sans). Body 16px.
- Layout:
  - Use a simple spacing scale (4/8/12/16/24).
  - Card-based layout, generous whitespace.
- Responsive breakpoints (for layout decisions): Mobile ≤480, Tablet 481–768, Desktop ≥769.

## Scheduling Rules (must implement in prototype logic)
- Booking increment: **30 minutes**.
- Session length options: **30 / 60 / 90 minutes** (default 60).
- Studio business hours default: **6:00 AM–10:00 PM**, open 7 days/week.
- Resource-based conflicts: a resource cannot have overlapping bookings.
- Prep-time buffer per resource:
  - After-session buffer exists (minimum requirement)
  - Default: **15 minutes**
  - Configurable range: **5–30 minutes**
  - Suggested guidance (display as helper text): Sauna 10–15; Cold plunge 15–20
- Cancellation policy:
  - Free cancellation until **24 hours** before booking start.
  - If canceled within 24 hours: allow “Cancel” but mark status as **No-show**.

## Reminder Rules (simulate only)
- Default reminders:
  - 24 hours before via “SMS + Email”
- Optional reminder:
  - 1 hour before via “SMS only” (toggle on/off in settings)
- In prototype, display reminder schedule summary on booking form and confirmation.

## Data Model (use these shapes; store in localStorage)
Use ISO strings for datetimes.

### Resource
```json
{
  "id": "res_sauna_1",
  "name": "Sauna Room 1",
  "type": "sauna",
  "bufferMinutesAfter": 15
}
```

### StudioSettings
```json
{
  "timeZone": "America/Chicago",
  "openDays": [0,1,2,3,4,5,6],
  "businessHours": { "start": "06:00", "end": "22:00" },
  "bookingIncrementMinutes": 30,
  "sessionLengthOptionsMinutes": [30,60,90],
  "defaultSessionLengthMinutes": 60,
  "cancellationCutoffHours": 24,
  "reminders": { "enable24h": true, "enable1hSms": false }
}
```

### Booking
```json
{
  "id": "bk_001",
  "resourceId": "res_sauna_1",
  "startAt": "2025-12-20T16:00:00-06:00",
  "durationMinutes": 60,
  "status": "scheduled",
  "client": { "name": "Alex Morgan", "email": "alex@example.com", "phone": "+1 512-555-0123" },
  "createdAt": "2025-12-17T12:00:00-06:00",
  "updatedAt": "2025-12-17T12:00:00-06:00",
  "remindersPlanned": [
    { "channel": "sms", "sendAt": "2025-12-19T16:00:00-06:00" },
    { "channel": "email", "sendAt": "2025-12-19T16:00:00-06:00" }
  ]
}
```

Booking statuses to support in UI:
- `scheduled`
- `rescheduled`
- `canceled`
- `no_show`

## Mock Data (seed on first load)
- Create 5 resources:
  - Sauna Room 1/2/3 (type sauna)
  - Cold Plunge 1/2 (type cold_plunge)
- Seed a few example bookings across different resources and times so “Booked” and “Buffer time” states appear.

## App Structure
Create a small multi-screen prototype with simple routing/tabs:

### Client View (mobile-first, bottom nav)
Destinations:
1) **Book** (Availability)
2) **My Booking**
3) **Settings** (client-visible reminder toggle only; staff-only settings hidden unless staff toggle is on)

### Staff View (desktop-friendly)
Include a “Staff mode” toggle in the header that reveals:
- Full **Studio Settings** screen (business hours, session lengths, resources + buffers, reminder toggles, cancellation policy).

## Screens and Requirements

### 1) Availability (by resource)
Purpose: choose resource, date, session length, then pick a start time.

UI elements:
- Resource selector (chips or dropdown)
- Date picker (calendar)
- Session length selector (30/60/90)
- Time-slot list for the day (30-min increments within business hours)
- Each slot has states:
  - Available (selectable)
  - Unavailable: Booked
  - Unavailable: Buffer time

Behavior:
- When a start time is selected, validate that the entire session duration plus buffer does not conflict.
- If invalid, show inline explanation and keep it unselectable.
- Show a sticky summary strip (resource, date/time, duration, cancellation policy snippet).
- Primary CTA: “Continue” → Booking Form.

### 2) Booking Form
Fields (required):
- Name
- Email
- Phone number (US format validation acceptable)

UI:
- Selected booking summary (resource + start + duration)
- Reminder policy summary (24h SMS+Email; optional 1h SMS toggle)
- Confirm button

Behavior:
- On confirm, create booking, compute `remindersPlanned` according to settings, persist to localStorage.
- Navigate to Confirmation.

### 3) Booking Confirmation
UI:
- Success state
- Booking details (resource, date/time, duration)
- Reminder schedule summary (what will be sent and when; simulated)
- Cancellation cutoff timestamp (computed: startAt - 24h)
- Actions:
  - “Reschedule” → goes back to Availability with this booking context
  - “Cancel booking” → goes to Cancel flow

### 4) My Booking (Manage Booking)
UI:
- Show next upcoming booking (if any) and status
- “Reschedule” and “Cancel” actions

Cancel behavior:
- If now is more than 24h before start: status → `canceled`
- If within 24h: status → `no_show`
- Show clear explanation text for both outcomes.

Reschedule behavior:
- Allow selecting a new slot and/or resource.
- Enforce buffer conflict rules.
- Update status to `rescheduled` and update reminders accordingly.

### 5) Studio Settings (staff)
Sections:
- Business hours (start/end) + open days (simple checkboxes)
- Session length options + default
- Resources list
  - Add/edit resource name + type
  - Set `bufferMinutesAfter` (5–30) with suggested guidance
- Reminders
  - 24h (always on by default; allow toggle but warn if off)
  - 1h SMS toggle
- Cancellation policy (24h cutoff fixed for MVP; show as read-only with explanation)

Behavior:
- Changes persist to localStorage and immediately affect availability calculations.

## Availability Calculation (must be correct)
Given:
- selected resource
- date
- session length
- resource buffer after session
- existing bookings for that resource

Generate 30-min start times within business hours and mark each as available/unavailable.

Conflict logic:
- A proposed booking occupies `[start, start + duration]`.
- The resource is blocked until `[start + duration + bufferAfter]`.
- Any overlap with existing booking occupied+buffer windows makes the proposed slot unavailable.

## UX Copy (examples)
- Unavailable slot reason: “Unavailable: booked” / “Unavailable: prep-time buffer”
- Cancellation helper text: “Free cancellation until 24 hours before start time.”

## Success Criteria (what “done” means)
- Client can book, view, reschedule, and cancel with correct status outcomes.
- Availability disables invalid times and explains why.
- Prep-time buffers visibly impact availability.
- Staff can change buffers and see availability update.
- All state persists via localStorage (refresh-safe).

