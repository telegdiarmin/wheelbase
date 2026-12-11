# Wheelbase — Product Requirements Document

- **Version**: 0.2
- **Last updated**: 2026-12-10

---

## 1. Problem statement

Vehicle owners must continuously satisfy a set of legal and administrative obligations to keep a vehicle road-legal. In Hungary it means a valid registration certificate (*forgalmi engedély*) with a non-expired technical inspection (*műszaki vizsga*), a registration card (*törzskönyv*), mandatory liability insurance (*KGFB*), and the vehicle tax (*gépjárműadó*). These obligations live across different documents, carry different deadlines and renewal cycles, and are easy to miss.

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
- GDPR compliance is **out of scope** (strive for maximal safety within rational boundaries).
- See *Out of scope & future* for the full deferred list.

## 3. Users

- A single **owner** user. Every registered vehicle is owned by the current user (sharing/operator roles are out of scope).
- The user can act as their own **contractor** (self-service) or name an external contractor for workshop events.

## 4. User stories

1. As a user, I can register and log in.
   `US-auth` — Related: [FR-auth-register](#fr-auth-register), [FR-auth-login](#fr-auth-login), [FR-auth-edit](#fr-auth-edit)

2. As a user, I can register a vehicle through a guided wizard and have its registration-related events and documents linked automatically.
   `US-vehicle-register` — Related: [FR-vehicle-wizard](#fr-vehicle-wizard), [FR-vehicle-pending](#fr-vehicle-pending), [FR-vehicle-registration](#fr-vehicle-registration), [FR-event-assessment-map](#fr-event-assessment-map)

3. As a user, I can see my vehicle's road-readiness at a glance.
   `US-road-readiness` — Related: [FR-vehicle-states](#fr-vehicle-states), [FR-dashboard-status](#fr-dashboard-status)

4. As a user, I can log and schedule events (inspections, service, etc.) across a vehicle's life.
   `US-events` — Related: [FR-event-schedulable](#fr-event-schedulable), [FR-event-after-fact](#fr-event-after-fact), [FR-event-statuses](#fr-event-statuses), [FR-event-gating](#fr-event-gating), [FR-event-assessment](#fr-event-assessment)

5. As a user, I am reminded before a deadline and can act on the reminder.
   `US-reminders` — Related: [FR-deadline-derived](#fr-deadline-derived), [FR-deadline-lead-time](#fr-deadline-lead-time), [FR-notify-channels](#fr-notify-channels), [FR-notify-actions](#fr-notify-actions)

6. As a user, I can track the documents that keep my vehicle legal, including their renewals.
   `US-documents` — Related: [FR-doc-types](#fr-doc-types), [FR-doc-recurring](#fr-doc-recurring), [FR-doc-event-linked](#fr-doc-event-linked), [FR-doc-expiry](#fr-doc-expiry), [FR-doc-mot](#fr-doc-mot)

7. As a user, I can track issues with my vehicle and their severity.
   `US-issues` — Related: [FR-issue-severity](#fr-issue-severity)

8. As a user, I can track consumables and when they need replacing.
   `US-consumables` — Related: [FR-consumable](#fr-consumable)

9. As a user, I can record odometer readings and see the current one.
   `US-odometer` — Related: [FR-odo-prompt](#fr-odo-prompt), [FR-odo-monotonic](#fr-odo-monotonic), [FR-odo-current](#fr-odo-current)

10. As a user, I can archive a vehicle when I sell or gift it.
    `US-archive` — Related: [FR-vehicle-disposal](#fr-vehicle-disposal)

## 5. Functional requirements

### Account & access

1. Registration requires an email address (for notifications) and a display name. (The identity/username depends on the auth approach — own vs provider — deferred to the TAR; the user ID is not editable and may not be visible.)
   <a id="fr-auth-register"></a>`FR-auth-register`

2. Login/registration: a user logs in and lands on their home.
   <a id="fr-auth-login"></a>`FR-auth-login`

3. A user can edit their display name, email address and password after registration via a dedicated UI.
   <a id="fr-auth-edit"></a>`FR-auth-edit`

4. Application settings: email notifications on/off, lead-time default (30 days) with per-document override, and language (Hungarian/English).
   <a id="fr-settings"></a>`FR-settings`

### Vehicle lifecycle

1. A vehicle has one of three lifecycle states: **pending → active → archived**.
   <a id="fr-vehicle-states"></a>`FR-vehicle-states`

2. A vehicle has a required **display name** and an **icon/emoji** (visual identity; photo upload is a future feature).
   <a id="fr-vehicle-name"></a>`FR-vehicle-name`

3. **Register-vehicle wizard** — a conditional chain of events/assessments and document forms:
   intake (vehicle type → acquisition type **Purchase / Gift / Already-owned**; inheritance deferred) → **KGFB** (standalone document, prerequisite) → **validity check** (if required) → **registration**. Each step is an event or document form, linked by the wizard; on completion the registration produces the forgalmi + törzskönyv and the vehicle becomes active.
   <a id="fr-vehicle-wizard"></a>`FR-vehicle-wizard`

4. Purchase/Gift → the vehicle starts **pending**, with a blank identity (no make/VIN) until its own forgalmi is recorded.
   <a id="fr-vehicle-pending"></a>`FR-vehicle-pending`

5. Already-owned → the vehicle starts **active** with the existing forgalmi.
   <a id="fr-vehicle-active"></a>`FR-vehicle-active`

6. Registration completes (→ **active**) only when **KGFB is present and the validity check has succeeded**; it produces the forgalmi + törzskönyv (törzskönyv pending delivery).
   <a id="fr-vehicle-registration"></a>`FR-vehicle-registration`

7. A pending vehicle escalates to **warning** after its registration deadline (acquisition + 15 days) passes.
   <a id="fr-vehicle-escalate"></a>`FR-vehicle-escalate`

8. Disposal (sell/gift) is an event plus archiving the vehicle.
   <a id="fr-vehicle-disposal"></a>`FR-vehicle-disposal`

### Events

1. Schedulable event types (future appointment date, deadline derived): validity check, MOT, registration, service, administrative procedure, inspection, custom.
   <a id="fr-event-schedulable"></a>`FR-event-schedulable`

2. After-the-fact event types (logged with a past date): purchase, gift, sell, accident, breakdown, towing.
   <a id="fr-event-after-fact"></a>`FR-event-after-fact`

3. Event statuses: `scheduled → done / missed / cancelled`. Past events are logged **done** only (no retroactive missed/cancelled). When a scheduled event's appointment date passes, the app prompts the user to report the outcome — email once (if enabled), in-app persistent until reported or dismissed; an unreported event becomes **missed** automatically.
   <a id="fr-event-statuses"></a>`FR-event-statuses`

4. Field rules: **name is mandatory** for non-trivial events (service, administrative procedure, inspection, custom — too broad to be meaningful with a generic name); all other events use a default name, overwritable by the user. **All other fields are optional** (contractor, odometer reading, cost, description, notes, location, etc.).
   <a id="fr-event-fields"></a>`FR-event-fields`

5. Gated transition: an event becomes **done** only when its required info is correct — name (non-trivial events) present, and for a **service** event at least **one part** and all linked issues/consumables/parts **resolved** or **deferred**.
   <a id="fr-event-gating"></a>`FR-event-gating`

6. The assessment captures the **outcome** (result + documents); "mark done" presents it. `result` belongs to the assessment (not an event field), though shown on the event.
   <a id="fr-event-assessment"></a>`FR-event-assessment`

7. Assessment map (per event type): validity check → result (pass/fail) + certificate no. + date; MOT → result, and on pass appends a validity date to the forgalmi history; inspection → result; registration → produces forgalmi + törzskönyv; administrative → document walkthrough (which documents changed); service → document follow-up (e.g. a Certificate); simple/custom → none.
   <a id="fr-event-assessment-map"></a>`FR-event-assessment-map`

8. A service event links three directly-editable collections — **issues**, **parts**, **consumables** — each marked resolved or deferred; a service requires **at least one part**.
   <a id="fr-event-service"></a>`FR-event-service`

9. Custom events have **no assessment** in the MVP.
   <a id="fr-event-custom"></a>`FR-event-custom`

10. The user can be the **contractor** (self-service) on a workshop event.
    <a id="fr-event-contractor"></a>`FR-event-contractor`

### Documents

1. Document types: driver's license (user-level; validity affects all the user's vehicles), registration certificate, registration card, highway pass, parking pass, insurance (KGFB/CASCO/user-named), tax, certificate, custom.
    <a id="fr-doc-types"></a>`FR-doc-types`

2. Recurring documents: **fixed** calendar date (gépjárműadó, April 15) or **user-set** recurrence (weekly/monthly/quarterly/semi-annual/annual/custom); recurring documents keep a **history** of validity periods.
    <a id="fr-doc-recurring"></a>`FR-doc-recurring`

3. Some documents are event-linked and others are not: a document is *event-linked* when it can only be issued or changed by an **authority act** (the forgalmi and törzskönyv are produced by a registration, an MOT, or an administrative procedure) — so it is read-only and changes only via that event. A document is *standalone* when the **user arranges it directly** (KGFB, driver's license, passes, insurance, tax) — so it is user-editable.
    <a id="fr-doc-event-linked"></a>`FR-doc-event-linked`

4. Törzskönyv is **pending delivery** (sent by post, 2–3 weeks) until the user confirms receipt; it is not a roadworthiness prerequisite but is required to sell the vehicle.
    <a id="fr-doc-pending"></a>`FR-doc-pending`

5. Every document with an expiry notifies the user before expiry (event-linked ones direct to schedule the extending event; standalone ones direct to renew).
    <a id="fr-doc-expiry"></a>`FR-doc-expiry`

6. A passed MOT appends a new validity date to the forgalmi's **history** (never overwrites).
    <a id="fr-doc-mot"></a>`FR-doc-mot`

7. A **certificate** is a compliance certificate issued by an authority (via administrative) or a contractor (via service) for a vehicle alteration (e.g. window-tint film, towbar, LPG conversion, tuning parts).
    <a id="fr-doc-certificate"></a>`FR-doc-certificate`

### Deadlines & reminders

1. Derived deadlines: registration = acquisition + 15 days; validity check = before the registration deadline (certificate valid 60 days, single use); MOT = the forgalmi's validity date; KGFB = user-set; gépjárműadó = fixed April 15.
    <a id="fr-deadline-derived"></a>`FR-deadline-derived`

2. Lead time: default **30 days** before expiry, overridable **per document**.
    <a id="fr-deadline-lead-time"></a>`FR-deadline-lead-time`

3. Notifications: **in-app** (non-optional, on both dashboards) + **email** (default on, opt-out in settings). PWA push is future.
    <a id="fr-notify-channels"></a>`FR-notify-channels`

4. Notification actions: a warning's notification offers the corresponding action — consumable due → schedule a **service**; forgalmi about to expire → schedule a **MOT**; KGFB/tax/license/passes → add/update the document (no event to schedule).
    <a id="fr-notify-actions"></a>`FR-notify-actions`

### Odometer

1. Prompt for a reading on the last day of each month; at least one reading per month; intermittent readings anytime; a missed month stays an alert until dismissed or a reading is added.
    <a id="fr-odo-prompt"></a>`FR-odo-prompt`

2. Every reading (new or edited) is validated for monotonic increase: `previous ≤ value ≤ next` (by date); out-of-bounds is rejected with a clear message.
    <a id="fr-odo-monotonic"></a>`FR-odo-monotonic`

3. Soft outlier guard: once ≈3 readings exist, warn when a new reading's increment is implausible vs. the recent trend (time-normalized km/day, adaptive rolling window) — a dismissible warning, not a block.
    <a id="fr-odo-outlier"></a>`FR-odo-outlier`

4. The current (latest) reading is shown as a dashboard widget.
    <a id="fr-odo-current"></a>`FR-odo-current`

5. Workshop events capture the odometer reading (optional); editing one recomputes that consumable's distance-based "due at".
    <a id="fr-odo-event"></a>`FR-odo-event`

### Issues & consumables

1. Issues: severity low/medium/high (low = aesthetic or not preventing sustained use); linked to a vehicle and/or a service event; resolved issues archive, deferred stay active.
    <a id="fr-issue-severity"></a>`FR-issue-severity`

2. Consumables: per-vehicle, predefined (tires, engine oil, transmission oil, oil filter, air filter, HEPA filter, wipers) or custom; depend on odometer and/or time (≥1 interval); keep a full replacement history; a consumable resets only when resolved in a service event, otherwise carried forward.
    <a id="fr-consumable"></a>`FR-consumable`

### Dashboard & status

1. A top-level **vehicle scope selector** (All vehicles / a specific vehicle) scopes the app's views; the same views work for both scopes; each vehicle has an icon/emoji in the selector, and pending vehicles are visually distinct.
    <a id="fr-dashboard-selector"></a>`FR-dashboard-selector`

2. Road-readiness status (**dark cockpit**): OK / warning / error, plus **pending** for pre-registration vehicles.
    - **OK**: valid driver's license (user-level) + valid forgalmi (non-expired MOT date) + registration card + valid KGFB + taxes paid + no issue above low.
    - **Warning**: license/document expiring within 30 days, a roadworthiness event (validity check/registration/MOT) missed, or a medium issue.
    - **Error**: license/document expired, or a high issue.
    <a id="fr-dashboard-status"></a>`FR-dashboard-status`

3. **Dark cockpit principle** (borrowed from Airbus flight-deck design): the interface is quiet when everything is normal — a calm green status and no alerts; information and alerts surface only when something needs attention, so anomalies stand out and the user isn't nagged when all is well.
    <a id="fr-dashboard-dark-cockpit"></a>`FR-dashboard-dark-cockpit`

4. Basic search across vehicles, events, and documents.
    <a id="fr-search"></a>`FR-search`

## 6. Non-functional requirements

1. **Performance** — performance is prioritized over robustness.
   `NFR-performance`

2. **Internationalization** — Hungarian and English.
   `NFR-i18n`

3. **Platform** — web-based, installable as a PWA; autosave with optimistic updates.
   `NFR-platform`

4. **Data retention** — archive-first (soft delete) wherever feasible; hard delete only as an explicit second step.
   `NFR-archive`

5. **Safety** — GDPR compliance is out of scope, but the app strives for maximal safety within rational boundaries (personal data handled carefully).
   `NFR-safety`

6. **Input validation** — basic format validation of rendszám and alvázszám on the forgalmi entry.
   `NFR-validation`

7. **Cost** — cost can be recorded on events/documents/issues/consumables (informational, optional); MVP is HUF, multi-currency prepared for the future.
   `NFR-cost`

## 7. Domain model

### Terminology

- **Assessment** — records the **output** of an act: a result (pass/fail), produced/edited documents, or a reading. Applied to events with a result or document effect (validity check, MOT, inspection, registration, administrative, service) and to recurring readings (odometer). An assessment is one kind of **action**.
- **Warning** — a **condition** that something requires attention (a document expiring or expired, a scheduled event missed, a medium/high issue). This is what feeds the operational envelope's OK / warning / error status.
- **Notification** — the way the user's attention is drawn to something (an in-app panel/widget, email, and later push). The user is always notified by some form of notification.
- **Action** — what a notification points to: an **assessment**, **creating an event**, **adding/updating a document** or something else.
- **Widget** — a unit of information displayed on the dashboard.

### Editability

- **Editable** — vehicle display name/icon/description; event general fields (name, description, notes, contractor, cost, odometer reading, dates, location, previous/next owner); standalone documents (KGFB, driver's license, passes, insurance, tax); issues; consumables; odometer readings (with monotonic validation); user display name.
- **Immutable (set once)** — vehicle type (Car/Motorcycle); event type; user ID (also not necessarily visible to the user).
- **Locked once done** — an event's outcome (result + produced documents) is immutable after the event is **done**.
- **Event-linked, read-only** — forgalmi, törzskönyv, certificate: change only via their producing event, never by direct editing. A typo in an entered value is fixed by **re-opening the producing event in a correction mode** — a clearly-discriminated correction, not a new event.
- **Derived (never edited)** — deadlines, OK/warning/error status, current odometer reading, consumable "due at".
- **Archive-first** — every object can be archived (soft-deleted), restored, or hard-deleted as an explicit second step.

### Entities

- **User** — email (required, for notifications), display name (to greet the user); identity/username depends on the auth solution (deferred to the TAR). Owns vehicles; holds a user-level driver's license.
- **Vehicle** — type (Car / Motorcycle), display name (required), icon/emoji, description, owner; lifecycle pending → active → archived; identity defined by its forgalmi.
- **Event** — type, name, description, notes, vehicle, appointment date (scheduled) / date (after-the-fact), owner, previous owner (purchase/gift), next owner (gift/sell), location, destination (towing), contractor (who performed the work — can be the user), cost, odometer reading, issues (service). Outcome (result + documents) is captured by the assessment.
- **Document** — vehicle (when applicable) or user-level; name (when applicable), description, valid-from date, expiration date, cost; recurring flag with history.
- **Issue** — name, description, vehicle, date detected, severity (low/medium/high), affected part (engine, suspension, tires, exhaust, bodywork, steering, brakes, transmission, interior, unknown).
- **Consumable** — category (type, replacement interval time/distance) + value (name, description, manufacturer, type, date of manufacture, price); full replacement history.
- **Odometer** — readings (date, value), monotonic validation.

### Views (information schema)

One set of views works for both the all-vehicles and a single-vehicle scope, switched by the top-level vehicle scope selector:

- **Dashboard** — status overview plus **widgets** (current odometer reading, upcoming events, notifications). The dashboard displays information via widgets; which widgets exist and how they are laid out is a UX/UI design topic.
- **Timeline** — events over time.
- **Documents**, **Issues**, **Consumables** — lists.
- **Settings** and **Search**.

### Interaction model

- **Wizards** (conditional chains of assessments): Register vehicle, Disposal, MOT.
- **Single assessment** (no wizard): validity check, service, administrative, inspection.
- **Simple events** (no assessment): purchase, gift, sell, accident, breakdown, towing.
- **Custom events**: no assessment.

### Core principle

**Deadline ≠ event** — documents carry deadlines (validity/expiration); acts are recorded as events with explicit dates; no predicted events.

### Event types

| # | Type | Schedulable | Assessment |
|---|---|---|---|
| 1 | Purchase | no | none |
| 2 | Gift | no | none |
| 3 | Sell | no | none |
| 4 | Validity check ("eredetvizsga") | yes | result + certificate no. + date |
| 5 | MOT ("műszaki vizsga") | yes | result; on pass → forgalmi |
| 6 | Registration ("átírás") | yes | produce forgalmi + törzskönyv |
| 7 | Administrative procedure | yes | document walkthrough |
| 8 | Accident | no | none |
| 9 | Breakdown | no | none |
| 10 | Towing | no | none |
| 11 | Inspection | yes | result |
| 12 | Service | yes | document follow-up |
| 13 | Custom | yes | none |

### Relationships

- User 1—* Vehicle (owner)
- User 1—1 Document (driver's license, user-level)
- Vehicle 1—* Event / Document / Issue / Consumable
- Document 1—1 (optional) Event
- Issue *—1 (optional) Event (service)
- Consumable *—* Event (service; reset on resolve)
- Odometer 1—* readings per Vehicle

## 8. Out of scope & future

Deferred to the feature backlog (`drafts/10-feature-ideas.md`): calendar sync, tire-change alerts, expenses, fueling, government data lookup (JSZP/NAV), document scanning/OCR, recall notices, multi-user garage/sharing, co-ownership, import/honosítás, TCO, insurance helper, resale valuation, push/SMS, vignette/parking reminders, charts/reports, trip log, data export/backup, offline mode, model benchmarking, the contract document, the odometer history graph, and the rare multi-reading conflict-resolution UI.

## 9. Open decisions & deferrals

- **Deferred to TAR**: auth approach, the notification/alerting service implementation (scheduling/cron/delivery), PWA push.
- **Deferred to design**: the design-level questions in `drafts/09-design-questions.md` (notification UX, timeline rendering, wizard/assessment visuals, vehicle-detail layout, mobile, empty states).

## 10. Definition of done

The MVP is done when a user can register, log in, add a vehicle through the wizard, see its road-readiness status, log/schedule events with gated assessments, track documents (including recurring renewal and the forgalmi validity history), record odometer readings with monotonic + outlier validation, receive in-app and email reminders with the correct actions, and archive a vehicle — in Hungarian and English, as an installable PWA.
