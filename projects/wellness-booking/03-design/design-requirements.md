# Design Requirements: Wellness Booking (Prototype)

## Document Metadata
- **Project**: Wellness Booking
- **Type**: Design Requirements
- **Version**: v1 (draft)
- **Baseline Date (for “current” references)**: 2025-12-17 (JST)
- **Source requirements**: `projects/wellness-booking/02-requirements/requirements.md`

---

## 1) Design Vision

### 1.1 Goal
Enable fast, self-serve booking for recovery studio clients while giving owners/operators confidence that resources will not be double-booked and that prep-time constraints are respected.

### 1.2 Principles
- **Clarity over density**: prioritize the next action and a readable schedule.
- **Resource-first mental model**: the UI should reflect how studios operate (rooms/equipment readiness).
- **Error prevention**: make invalid times unselectable and explain why.
- **Minimal friction**: clients should book in under 60 seconds on the happy path.
- **Admin confidence**: staff views should make buffers and conflicts obvious.

### 1.3 Brand personality
Calm + Premium + Minimal (user-provided direction).

---

## 2) UI/UX Concept

### 2.1 Primary device target
Mobile-first (client) / Desktop-friendly (staff) (user-provided direction).

### 2.2 Key user flows (MVP)
These flows must align with `requirements.md`:
1. Client views availability per resource → selects a slot → enters required info → confirms booking.
2. Client views existing booking → reschedules to a new available slot.
3. Client cancels booking (free until 24 hours prior; otherwise treated as no-show).
4. Staff configures studio scheduling defaults and per-resource prep-time.

### 2.3 Interaction patterns
- **Availability selection**: calendar + time-slot list, scoped to a single resource at a time.
- **Guided forms**: step-by-step booking form with inline validation.
- **Status visibility**: booking confirmation and reminder policy summary after booking.
- **Rule transparency**: show cancellation cutoff time and prep-time rules where relevant.

---

## 3) Visual Design

### 3.1 Color palette
User-provided palette direction:
- Primary: Deep teal `#1A5F5E`
- Secondary: Sage green `#6B8E6B`
- Background: Warm off-white `#FAFAF8`
- Text: Charcoal `#2D2D2D`

CTA color (user decision):
- Primary CTA: Deep teal `#1A5F5E`

Semantic colors (user-provided direction; exact hex codes can be finalized later if needed):
- Success: soft green
- Warning: warm amber
- Error / no-show: muted coral

### 3.2 Typography
Typography direction (user-provided):
- Modern sans-serif: Inter, DM Sans, or system font stack
- Body text: 16px

Prototype default (within the allowed set):
- Font family: Inter (fallback to DM Sans, then system UI)

### 3.3 Iconography and imagery
**TBD** (no guidance provided).  
Use simple line icons and avoid heavy imagery unless a brand direction is defined.

---

## 4) Design System Elements

### 4.1 Core components (MVP)
- Header / navigation
- Resource selector (chips or dropdown)
- Date picker (calendar)
- Time-slot list (with disabled states and reasons)
- Booking form (name/email/phone required)
- Primary/secondary buttons
- Alerts (success, warning, error)
- Confirmation screen
- Settings forms (studio hours, session lengths, buffers, reminder toggles)

### 4.2 Layout and spacing
- Use a consistent spacing scale (e.g., 4/8/12/16/24).
- Prefer card-based layout for scannability.
- Use ample whitespace to support the calm/minimal brand direction.

### 4.3 Responsive breakpoints
Use a simple set for prototype:
- Mobile: ≤ 480px
- Tablet: 481–768px
- Desktop: ≥ 769px

### 4.4 Navigation (mobile)
Mobile prototype should use a bottom navigation with 3–4 primary destinations (exact labels TBD):
- Availability / Book
- My Booking
- Settings (if exposed to clients; otherwise staff-only)

---

## 5) Brand Identity

No brand assets provided yet.  
**TBD**: logo, brand colors, brand voice.

---

## 6) Accessibility Requirements

Minimum for prototype:
- Keyboard navigable controls where feasible
- Clear focus states
- Do not rely on color alone for availability vs unavailable

Target WCAG level: **TBD** (recommend AA for production; prototype can aim for AA where practical).

---

## 7) Responsive Design

Approach: **TBD** (recommend mobile-first for client booking).  
Prototype must work on mobile for booking flow and remain usable on desktop for staff configuration.

---

## 8) Booking Interaction Rules (MVP UI implications)

### 8.1 Booking time increment
Booking increment (user-provided): **30 minutes**.

UI implications:
- Time-slot lists should display 30-minute increments.
- If a session length is 60/90 minutes, selecting a start time should block the appropriate number of increments.
