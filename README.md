# RailSaathi — Train tickets for first-time users

Confidence-first train booking concept for **Pixelcraft 2026, brief DS-01** (solo entry, Ratnesh Saxena).

> "Your first journey, without the guesswork."

## What it is

A single self-contained prototype (`index.html`, no build step, no backend) that walks a first-time traveller through search → choose → pay → ticket, explaining every railway status in plain language before they pay — and recovering gracefully when verification is interrupted.

- **Search** — full station names first, codes secondary; Tatkal introduced by purpose, not jargon.
- **Choose** — train 05591, Patliputra → Mumbai LTT; Sleeper RAC 64, 3A Confirmed, 2A Waitlist; Tatkal toggle changes availability and fare.
- **Review & pay** — "Know before you pay" summary; simulated payment and verification.
- **Verification interruption & recovery** — the hero screen: saved state, resume without re-entry.
- **Ticket** — sample ticket (DEMO-05591), print-ready, with "what happens next".
- Full English/Hindi toggle, keyboard-complete journey, WCAG AA contrast, works at 200% zoom and 320px width.

## Files

- `index.html` — the prototype
- `case-study.html` — the one-page case study

## Demo data only

All trains, fares, availability, payments and tickets are simulated. RailSaathi is an independent design concept, not an official railway booking service. No real booking is made and no real payment is taken.

## AI disclosure

AI tools were used in brainstorming (Notion AI, ChatGPT) and in building this prototype (Muse). No real user testing has been run yet.
