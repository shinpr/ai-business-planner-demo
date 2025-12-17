# Wellness Booking — v0 Prototype Guide (US English)

This guide explains how to use the accompanying `v0-prompt.md` to generate and iterate on a prototype in v0, and how to validate the key behaviors.

## Files
- `v0-prompt.md`: Copy/paste prompt content into v0 (machine-executable instructions).
- `design-requirements.md`: Reference design requirements used by the prompt.

## Recommended Workflow in v0
1. Paste `v0-prompt.md` into v0 and generate the initial prototype.
2. Verify the app has the required screens and that navigation works on mobile and desktop.
3. Test the scheduling rules and edge cases listed below.
4. Iterate by asking v0 for targeted adjustments (copy the exact acceptance criteria you want to fix).

## What to Validate (Checklist)

### Availability & Scheduling
- Time slots render in 30-minute increments between 6:00 AM and 10:00 PM.
- Session length selection (30/60/90) changes which start times are considered valid.
- Existing bookings block overlapping times for the selected resource.
- Prep-time buffer blocks additional time after sessions; slots inside the buffer appear as “Unavailable: prep-time buffer”.

### Booking Flow
- Booking form requires name/email/phone and blocks submission on missing/invalid values.
- Confirmation shows:
  - booking details
  - cancellation cutoff timestamp (start - 24 hours)
  - reminder plan (simulated)

### Reschedule & Cancel
- Rescheduling enforces the same conflict/buffer rules and updates status to `rescheduled`.
- Cancel >24 hours before start sets status to `canceled`.
- Cancel within 24 hours sets status to `no_show` and displays a clear explanation.

### Settings (Staff Mode)
- “Staff mode” toggle reveals Studio Settings.
- Changing a resource buffer (5–30 minutes) immediately affects availability for that resource.
- Reminder toggles affect the displayed reminder plan (simulated only).

### Persistence
- Refreshing the page keeps settings, resources, and bookings via localStorage.

## Useful Iteration Prompts (copy/paste into v0)
- “Make unavailable slots show a tooltip or inline reason label for ‘booked’ vs ‘buffer time’.”
- “Ensure time slot generation respects business hours and booking increment exactly.”
- “Improve mobile layout: bottom navigation, sticky summary strip, and large tap targets.”
- “Improve visual style to match calm/premium/minimal; apply the specified palette and typography consistently.”

## Non-Goals (intentional)
- Real SMS/email sending, real auth, backend/database, payments.

