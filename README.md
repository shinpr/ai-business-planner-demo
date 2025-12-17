# ai-business-planner Demo

This repository shows **what an AI-assisted planning workflow actually produces**: a realistic, reviewable set of documents that help you go from a rough idea to a prototype and a pitch.

> AI is used as a drafting assistant. You review each output and decide what to keep, change, or validate next.

## What is ai-business-planner?

[ai-business-planner](https://github.com/shinpr/ai-business-planner) helps you turn an idea into a concrete product proposal by organizing:

- what you believe (hypotheses),
- what you don't know yet (open questions),
- and what to test next (validation steps).

It does **not** aim to generate a "perfect" business plan.
Instead, it helps you reach user feedback faster by iterating:
**Hypothesis → Prototype → Feedback → Refine**

> This demo focuses on early-stage product discovery and validation — not detailed financial forecasting.

### What it produces

- Discovery Plan (problem, assumptions, competitive landscape, MVP hypothesis)
- Requirements / PRD (MVP scope, MoSCoW priorities, user stories)
- Design Spec (UI/UX concepts and key decisions)
- Prototype Spec (a build-ready prompt for tools like v0)
- Pitch Deck (Marp slides, exportable to PDF)

Details: https://github.com/shinpr/ai-business-planner

---

## Demo: Wellness Booking

> This is a fictional product created solely for demonstration purposes.

In this demo, we created **a B2B SaaS booking system for recovery studios**.

### Concept

A scheduling system that streamlines booking management for small recovery studios (sauna, cold plunge, etc.). It replaces Instagram DM and phone-based reservations with self-service booking, reducing double bookings and no-shows.

### Prototype Demo

A working prototype generated with v0:

![Prototype Demo](assets/demo.gif)

<details>
<summary>Screenshots</summary>

| Availability | My Booking | Staff Settings |
|:---:|:---:|:---:|
| ![Availability](assets/screenshot-availability.png) | ![My Booking](assets/screenshot-my-booking.png) | ![Staff Settings](assets/screenshot-staff-settings.png) |

</details>

---

## Generated Artifacts

Below are the documents produced during the workflow, including revision history.
The goal is to make assumptions and gaps explicit so you can validate them with users.

```
projects/wellness-booking/
├── 01-planning/          # Discovery plan & market research
│   ├── business-plan.md
│   ├── market-research.md
│   └── versions/         # Review history
├── 02-requirements/      # Requirements definition
│   ├── core-value.md
│   ├── requirements.md
│   └── versions/
├── 03-design/            # Design specifications
│   ├── ui-concept.md
│   ├── design-requirements.md
│   └── versions/
├── 04-prompts/           # Prototype specifications
│   ├── v0-prompt.md
│   ├── v0-guide.md
│   ├── design-requirements.md
│   ├── wellness-booking-prototype.zip
│   └── versions/
└── 07-artifacts/         # Proposal materials
    └── presentations/
        ├── proposal-slides.md
        ├── proposal-slides.pdf
        ├── speaker-notes.md
        └── versions/
```

### Key Outputs

| Order | Output | Why it matters | File |
|:---:|--------|----------------|------|
| 1 | Discovery Plan | What we believe + what to validate | [business-plan.md](projects/wellness-booking/01-planning/business-plan.md) |
| 2 | Requirements | What we will build first (MVP) | [requirements.md](projects/wellness-booking/02-requirements/requirements.md) |
| 3 | v0 Prompt | How the prototype was generated | [v0-prompt.md](projects/wellness-booking/04-prompts/v0-prompt.md) |
| 4 | Generated Code | One-shot output from v0 | [wellness-booking-prototype.zip](projects/wellness-booking/04-prompts/wellness-booking-prototype.zip) |
| 5 | Pitch Deck | What you'd present to stakeholders | [proposal-slides.pdf](projects/wellness-booking/07-artifacts/presentations/proposal-slides.pdf) |

---

## Try ai-business-planner

```bash
git clone https://github.com/shinpr/ai-business-planner.git
```

Open in Cursor or Windsurf and start with "I want to create a business plan for [your idea]".

## License

MIT License
