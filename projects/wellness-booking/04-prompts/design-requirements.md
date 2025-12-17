# Design Requirements: Wellness Booking (Prototype)

Source of truth: `projects/wellness-booking/03-design/design-requirements.md`

## Design Vision
- Goal: fast self-serve booking for clients while ensuring resource conflicts and prep-time constraints are respected.
- Principles: clarity over density; resource-first; error prevention; minimal friction; admin confidence.
- Brand personality: Calm + Premium + Minimal.

## Target Devices
- Mobile-first (client) / Desktop-friendly (staff).

## Visual Design
- Primary (CTA): `#1A5F5E`
- Secondary: `#6B8E6B`
- Background: `#FAFAF8`
- Text: `#2D2D2D`
- Semantic colors: success (soft green), warning (warm amber), error/no-show (muted coral)
- Typography: Inter (fallback allowed), body 16px
- Spacing scale: 4/8/12/16/24; card-based layout with ample whitespace
- Breakpoints: Mobile ≤480px; Tablet 481–768px; Desktop ≥769px

## Core Components (MVP)
- Header/navigation; bottom nav (mobile)
- Resource selector; date picker; time-slot list (disabled states + reasons)
- Booking form (name/email/phone required)
- Buttons (primary/secondary), alerts, confirmation
- Settings forms (hours, session lengths, resources, buffers, reminders)

## Booking Interaction Rules
- Booking increment: 30 minutes.
- Session lengths: 30 / 60 / 90 (default 60).

