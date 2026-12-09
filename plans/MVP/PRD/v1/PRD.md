# Wheelbase — Product Requirements Document

- **Version**: 0.1
- **Last updated**: 2026-12-09

---

## 1. Problem statement

Vehicle owners in Hungary must continuously satisfy a set of legal and administrative obligations to keep a vehicle road-legal: a valid registration certificate (*forgalmi engedély*) with a non-expired technical inspection (*műszaki vizsga*), a registration card (*törzskönyv*), mandatory liability insurance (*KGFB*), and the vehicle tax (*gépjárműadó*). These obligations live across different documents, carry different deadlines and renewal cycles, and are easy to miss.

There is no single place where a private owner can register a vehicle, see at a glance whether it is road-legal, and be proactively reminded before each deadline. **Wheelbase** solves this by tracking a vehicle as a set of real documents and events, deriving deadlines from them, and surfacing what needs attention.

## 2. Goals & non-goals

**Goals (MVP):**

- Register and manage vehicles, each driven by real documents and events.
- Track the documents that make a vehicle road-legal, with recurring renewal and validity history.
- Log the events of a vehicle's lifecycle (acquisition, inspections, service, disposal).
- Derive deadlines from documents and remind the user before expiry.
- Show a single status (OK / warning / error) per vehicle.
- Track issues, consumables, and odometer readings.

**Non-goals (MVP):**

- Fuel tracking, garage/multi-user sharing, operator (*üzembentartó*), multi-owner, inheritance, document scanning/OCR, data export/backup, import/honosítás, and architectural de-duplication of shared document fields.
- See *Out of scope & future* for the full deferred list.

## 3. Users

- A single **owner** user. Every registered vehicle is owned by the current user (sharing/operator roles are out of scope).
- The user can act as their own **contractor** (self-service) or name an external contractor for workshop events.

## 4. User stories

General narrative; the definitive detail is in the functional requirements.

1. As a user, I can register and log in.
2. As a user, I can register a vehicle through a guided wizard and have its documents linked automatically.
3. As a user, I can see my vehicle's road-readiness at a glance.
4. As a user, I can log and schedule events (inspections, service, etc.) across a vehicle's life.
5. As a user, I am reminded before a deadline and can act on the reminder.
6. As a user, I can track the documents that keep my vehicle legal, including their renewals.
7. As a user, I can track issues with my vehicle and their severity.
8. As a user, I can track consumables and when they need replacing.
9. As a user, I can record odometer readings and see the current one.
10. As a user, I can archive a vehicle when I sell or gift it.

## 5. Functional requirements

### Account & access

**FR-1** Registration requires an email address. *(Auth approach — own vs provider — is deferred to the TAR.)*
- Done when: a user cannot register without a valid email.

**FR-2** Login/registration: a user logs in and lands on their home.

### Vehicle lifecycle

**FR-3** A vehicle has one of three lifecycle states: **pending → active → archived**.
- Done when: a vehicle is always in exactly one of these states.

**FR-4** A vehicle has a required **display name** and an **icon/emoji** (visual identity; photo upload is a future feature).
- Done when: a vehicle cannot be saved without a display name.

**FR-5** Register-vehicle wizard: intake (vehicle type → acquisition type **Purchase / Gift / Already-owned**; inheritance deferred).
- Done when: the wizard collects type and acquisition type and branches accordingly.

**FR-6** Purchase/Gift → the vehicle starts **pending**, with a blank identity until its own forgalmi is recorded.
- Done when: a pending vehicle has no make/VIN until the forgalmi exists.

**FR-7** Already-owned → the vehicle starts **active** with the existing forgalmi.

**FR-8** Registration completes (→ **active**) only when **KGFB is present and the validity check has succeeded**; it produces the forgalmi + törzskönyv (törzskönyv pending delivery).
- Done when: the vehicle cannot become active without both prerequisites, and the two documents are recorded on completion.

**FR-9** A pending vehicle escalates to **warning** after its registration deadline (acquisition + 15 days) passes.
- Done when: the status changes to warning once the deadline is overdue.

**FR-10** Disposal (sell/gift) is an event plus archiving the vehicle.

### Events

**FR-11** Schedulable event types (future appointment date, deadline derived): validity check, MOT, registration, service, administrative procedure, inspection, custom.

**FR-12** After-the-fact event types (logged with a past date): purchase, gift, sell, accident, breakdown, towing.

**FR-13** Event statuses: `scheduled → done / missed / cancelled`. Past events are logged **done** only (no retroactive missed/cancelled).
- Done when: a past event cannot be marked missed or cancelled.

**FR-14** Gated transition: an event becomes **done** only after its required-field check passes — for workshop events (validity check, MOT, inspection, service) **contractor** + **odometer reading** are required (cost optional); for service, all linked issues/consumables/parts must be **resolved** or **deferred**.
- Done when: "mark done" is blocked with a warning until the required fields/object states are correct.

**FR-15** The assessment captures the **outcome** (result + documents); "mark done" presents it, and `result` belongs to the assessment (not an event field), though shown on the event.
- Done when: the result is entered via the assessment, not as a plain field.

**FR-16** Assessment map (per event type): validity check → result (pass/fail) + certificate no. + date; MOT → result, and on pass appends a validity date to the forgalmi history; inspection → result; registration → produces forgalmi + törzskönyv; administrative → document walkthrough (which documents changed); service → document follow-up (e.g. a Certificate); simple/custom → none.

**FR-17** A service event links three directly-editable collections — **issues**, **parts**, **consumables** — each marked resolved or deferred.

**FR-18** Custom events have **no assessment** in the MVP.

**FR-19** The user can be the **contractor** (self-service) on a workshop event.

### Documents

**FR-20** Document types: driver's license (user-level; validity affects all the user's vehicles), registration certificate, registration card, highway pass, parking pass, insurance (KGFB/CASCO/user-named), tax, certificate, custom.

**FR-21** Recurring documents: **fixed** calendar date (gépjárműadó, April 15) or **user-set** recurrence (weekly/monthly/quarterly/semi-annual/annual/custom); recurring documents keep a **history** of validity periods.

**FR-22** Event-linked documents are **read-only** for the user and change only via the producing event.
- Done when: the user cannot overwrite a forgalmi's fields directly.

**FR-23** Törzskönyv is **pending delivery** (sent by post, 2–3 weeks) until the user confirms receipt; it is not a roadworthiness prerequisite but is required to sell the vehicle.

**FR-24** Every document with an expiry notifies the user before expiry (event-linked ones direct to schedule the extending event; standalone ones direct to renew).

**FR-25** A passed MOT appends a new validity date to the forgalmi's **history** (never overwrites).

**FR-26** A **certificate** is a compliance certificate issued by an authority (via administrative) or a contractor (via service) for a vehicle alteration (e.g. window-tint film, towbar, LPG conversion, tuning parts).

### Deadlines & reminders

**FR-27** Derived deadlines: registration = acquisition + 15 days; validity check = before the registration deadline (certificate valid 60 days, single use); MOT = the forgalmi's validity date; KGFB = user-set; gépjárműadó = fixed April 15.

**FR-28** Lead time: default **30 days** before expiry, overridable **per document**.

**FR-29** Notifications: **in-app** (non-optional, on both dashboards) + **email** (default on, opt-out in settings). PWA push is future.

**FR-30** Reminder actions: consumable due → offer to schedule a **service**; forgalmi about to expire → offer to schedule a **MOT**; KGFB/tax/license/passes → warn only (renew + add document).

### Odometer

**FR-31** Prompt for a reading on the last day of each month; at least one reading per month; intermittent readings anytime; a missed month stays an alert until dismissed or a reading is added.

**FR-32** Every reading (new or edited) is validated for monotonic increase: `previous ≤ value ≤ next` (by date); out-of-bounds is rejected with a clear message.

**FR-33** Soft outlier guard: once ≈3 readings exist, warn when a new reading's increment is implausible vs. the recent trend (time-normalized km/day, adaptive rolling window) — a dismissible warning, not a block.

**FR-34** The current (latest) reading is shown on the dashboard.

**FR-35** Workshop events capture the odometer reading (and editing one recomputes that consumable's distance-based "due at").

### Issues & consumables

**FR-36** Issues: severity low/medium/high (low = aesthetic or not preventing sustained use); linked to a vehicle and/or a service event; resolved issues archive, deferred stay active.

**FR-37** Consumables: per-vehicle, predefined (tires, engine oil, transmission oil, oil filter, air filter, HEPA filter, wipers) or custom; depend on odometer and/or time (≥1 interval); keep a full replacement history; a consumable resets only when resolved in a service event, otherwise carried forward.

### Dashboard & status

**FR-38** A top-level **vehicle scope selector** (All vehicles / a specific vehicle) scopes the app's views; the same views work for both scopes.

**FR-39** Road-readiness status (**dark cockpit**): OK / warning / error, plus **pending** for pre-registration vehicles.
- OK: valid driver's license (user-level) + valid forgalmi (non-expired MOT date) + registration card + valid KGFB + taxes paid + no issue above low.
- Warning: license/document expiring within 30 days, a roadworthiness event (validity check/registration/MOT) missed, or a medium issue.
- Error: license/document expired, or a high issue.

**FR-40** Basic search across vehicles, events, and documents.

## 6. Non-functional requirements

- **NFR-1 — Performance**: performance is prioritized over robustness.
- **NFR-2 — Internationalization**: Hungarian, English, German.
- **NFR-3 — Platform**: web-based, installable as a PWA; autosave with optimistic updates.
- **NFR-4 — Data retention**: archive-first (soft delete) wherever feasible; hard delete only as an explicit second step.
- **NFR-5 — Privacy**: GDPR-compliant.
- **NFR-6 — Input validation**: basic format validation of rendszám and alvázszám on the forgalmi entry.
- **NFR-7 — Cost**: cost can be recorded on events/documents/issues/consumables (informational); MVP is HUF, multi-currency prepared for the future.

## 7. Domain model (summary)

- **User** — owns vehicles; holds a user-level driver's license.
- **Vehicle** — type, display name, icon; lifecycle pending → active → archived; identity defined by its forgalmi.
- **Event** — schedulable or after-the-fact; statuses scheduled/done/missed/cancelled; gated transition; an assessment captures the outcome (result + documents).
- **Document** — vehicle-linked or user-level; recurring (fixed or user-set) with history; event-linked documents are read-only.
- **Issue** — severity, linked to vehicle/service.
- **Consumable** — per-vehicle, time/distance intervals, full history.
- **Odometer** — monthly readings, monotonic validation, soft outlier guard.

The exhaustive detail (field lists, per-event assessment tables, flows) remains in `drafts/`.

## 8. Out of scope & future

Deferred to the feature backlog (`drafts/10-feature-ideas.md`): calendar sync, tire-change alerts, expenses, fueling, government data lookup (JSZP/NAV), document scanning/OCR, recall notices, multi-user garage/sharing, co-ownership, import/honosítás, TCO, insurance helper, resale valuation, push/SMS, vignette/parking reminders, charts/reports, trip log, data export/backup, offline mode, model benchmarking, the contract document, the odometer history graph, and the rare multi-reading conflict-resolution UI.

## 9. Open decisions & deferrals

- **Deferred to TAR**: auth approach, the notification/alerting service implementation (scheduling/cron/delivery), PWA push.
- **Deferred to design**: the design-level questions in `drafts/09-design-questions.md` (notification UX, timeline rendering, wizard/assessment visuals, vehicle-detail layout, mobile, empty states).

## 10. Definition of done

The MVP is done when a user can register, log in, add a vehicle through the wizard, see its road-readiness status, log/schedule events with gated assessments, track documents (including recurring renewal and the forgalmi validity history), record odometer readings with monotonic + outlier validation, receive in-app and email reminders with the correct actions, and archive a vehicle — all in Hungarian, English, and German, as an installable PWA.
