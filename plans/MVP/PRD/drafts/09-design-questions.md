# 9. Design Questions

Collected UI/UX questions to resolve systematically during the design phase (after the PRD is accepted).

## Notifications & warnings

- In-app persistent warnings: a notification center/bell with a list (dismiss/resolve), or status badges/sections on the dashboards only?
- How are warnings surfaced on the all-vehicle dashboard vs the vehicle detail view?

## Timeline

- Rendering of future scheduled events vs derived deadline markers (exact visual treatment).
- The "crawl through history" interaction (years → months → days) and how gaps (empty time) render.

## Dashboard

- Exact layout/sections of the all-vehicle overview (status report, upcoming events, maintenance, notifications).
- The "dark cockpit" presentation details.

## Wizard experience

- Visual pattern of the Register/Disposal/MOT wizards (progress indicator, branching).
- Save-and-resume of a pending vehicle mid-wizard.

## Vehicle detail view

- Visual layout of the Overview / Timeline / Documents / Issues / Consumables sections.
- Where odometer readings live (Overview + Consumables) and their presentation.

## Mobile

- Mobile-first quick actions (one-handed entry), responsive breakpoints for a PWA.

## Empty states

- Empty states for every list (no vehicles, no events, no documents, no issues, no consumables).

## Validation & data entry

- How rendszám / alvázszám format validation errors are presented.

## Assessment component

- The reusable assessment building blocks and how they compose into wizards (shared UX, conditional chaining).
