# 1. Overview & Scope

## Purpose

A platform where users manage the entire lifecycle of their vehicles, focused on the Hungarian environment and its process flows (documents, deadlines, events).

## Information schema (main parts)

One set of views works for **both** the all-vehicles and a single-vehicle scope, switched by a top-level **vehicle scope selector** (All vehicles / a specific vehicle).

- The selector sits above the content and changes the app's scope entirely.
- Each vehicle has a **visual identity**: an icon/emoji the user picks (photo upload is a future feature).
- Pending vehicles are visually distinct in the selector (name + "pending" badge; no forgalmi identity yet).

Views (the same regardless of scope):

- **Dashboard** — status overview (OK/warning/error), upcoming events, notifications.
- **Timeline** — events over time.
- **Documents**, **Issues**, **Consumables** — lists.
- **Odometer** — readings.
- **Settings** and **Search**.

## Product characteristics

- Web-based, installable as a PWA.
- Autosave with optimistic updates.
- Performance prioritized over robustness.
- Internationalized: Hungarian, English, German.
- Archive-first (soft delete) wherever feasible; hard delete only as an explicit second step.
- GDPR-compliant.

## MVP — in scope

- Users (registration requires an email address; login; profile; auth approach deferred to TAR).
- Vehicles (add/register, archive — see [Flows](07-flows.md)). Every vehicle has a required user-entered **display name**.
- Events (predefined + custom; schedulable or after-the-fact — see [Events](03-events.md)).
- Documents (vehicle-linked or user-level; recurring with history — see [Documents & deadlines](04-documents-and-deadlines.md)).
- Issues (severity, linked to vehicle/event).
- Consumables (per-vehicle; predefined or custom; full replacement history).
- Odometer reading (prompted on the last day of each month).
- Dashboards (all-vehicle + vehicle-specific) with status.
- Reminders & notifications (in-app + email — see [Reminders & notifications](06-reminders-and-notifications.md)).
- Basic search across vehicles/events/documents.
- Basic format validation of rendszám / alvázszám on the forgalmi entry.
- Disposal flow (sell/gift).

## MVP — out of scope (OOS)

- Fuel tracking (refuel events).
- Garage / multi-user sharing / permissions / operator (*üzembentartó*).
- Multi-owner / co-ownership.
- Inheritance as an acquisition type (deferred).
- Document scanning / OCR.
- Data export / backup (deferred; revisit for GDPR data portability).
- Import / honosítás (foreign-vehicle first registration, regadó).
- Architectural de-duplication of shared document fields (deferred — see note).

## Notes

- **Cost** can be recorded on every object (events, documents, issues, consumables) as informational data — not systematically processed. MVP is HUF only, with multi-currency (e.g. EUR) prepared for the future.
- Architectural decisions are deliberately deferred where they are not needed to define behavior (e.g. sharing identity fields between *forgalmi engedély* and *törzskönyv*).
- Auth approach and the notification/alerting service implementation are deferred to the TAR.
- Design-level decisions (notification UX, timeline rendering, etc.) are collected in [Design questions](09-design-questions.md).
