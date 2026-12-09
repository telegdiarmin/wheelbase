# 2. Domain Model

Entities and their relationships. Garage and multi-user sharing are `OOS (MVP)` — see [Overview & scope](01-overview-and-scope.md).

## User

- Properties: username, email address (required), password.
- Actions: register, edit, deactivate.
- A user can own one or more vehicles.
- Holds a **driver's license** — a user-level document; see [Documents & deadlines](04-documents-and-deadlines.md).

## Vehicle

- Properties: type (Car / Motorcycle), **display name (required)**, icon/emoji (visual identity; photo upload is future), description, owner.
- Actions: add (via Register vehicle wizard), edit, archive, restore, hard delete.
- A vehicle must have an owner user.
- A vehicle's identity (make, VIN, specs) is defined by its registration certificate.

### Lifecycle

A vehicle is in one of three lifecycle states, independent of its operational health:

1. **Pending** — acquired (Purchase/Gift) but registration (*átírás*) not yet complete.
   - Identity is **blank** until the user's own forgalmi is recorded; it is identified by its display name.
   - Can be linked to events/documents/issues/consumables like an active vehicle.
   - Tolerated during the legal window (registration due = acquisition date + 15 days); after that it escalates to **warning** (see [Operational envelope](05-operational-envelope.md)).
2. **Active** — registration completed (own forgalmi + törzskönyv recorded). Operational health applies.
3. **Archived** — sold/gifted/deactivated; recoverable (restore or hard delete).

"Already owned" acquisitions start **active** (the vehicle is already registered to the user).

## Event

- Properties: type, name, description, notes, vehicle, appointment date (scheduled events), date (after-the-fact events), owner, previous owner (purchase/gift), next owner (gift/sell), location, destination (towing), contractor (who performed the work — can be the user), cost (informational), odometer reading (workshop events), issues (service).
- The **outcome** (result + documents) is captured by the assessment, not as event fields — see [Events](03-events.md).
- Status for scheduled events: **scheduled → done / missed / cancelled** — see [Events](03-events.md).
- Actions: add, view, edit, archive, restore, hard delete.
- Events are log entries in a vehicle's history and cover the whole lifecycle.

## Document

- Base properties: vehicle (when applicable), name (when applicable), description, valid-from date, expiration date, cost (informational).
- Recurring flag with history — see [Documents & deadlines](04-documents-and-deadlines.md).
- Actions: add, view, edit (documents not linked to events), archive, restore, hard delete.
- A document is normally linked to a vehicle; a document can also be **user-level** (not tied to any vehicle) — e.g. the **driver's license**, whose validity affects all the user's vehicles.

## Issue

- Properties: name, description, vehicle, date detected, severity (low / medium / high), affected part (engine, suspension, tires, exhaust, bodywork, steering, brakes, transmission, interior, unknown).
- Severity: **low** = aesthetic or does not prevent sustained use (no roadworthiness impact); **medium** = affects mechanical systems, fix soon; **high** = risks safe operation, immediate action.
- Actions: add, view, edit, archive.
- Linked to a vehicle and/or a service event; pending while the event is scheduled.
- A resolved issue is archived; an unresolved issue stays active — see [Events](03-events.md).

## Consumable

- Per-vehicle; managed on the vehicle's detail view.
- Predefined consumables (tires, engine oil, transmission oil, oil filter, air filter, HEPA filter, wipers) or a custom one with the same fixed properties.
- Properties (category): type, replacement interval (time), replacement interval (distance).
- Properties (value): name, description, manufacturer, type, date of manufacture, price.
- Depends on **odometer and/or time**: at least one interval must be set.
- Keeps a **full history** of replacements (date, mileage, part); the latest replacement resets the interval.
- A consumable resets only when its replacement is resolved in a service event; otherwise carried forward — see [Events](03-events.md).

## Odometer

- A reading recorded at least once per month.
- The app prompts for a reading on the last day of the month.
- Intermittent readings are always possible anytime.
- A missed month stays as an alert until dismissed or a reading is added.
- The current (latest) reading is shown on the dashboard.
- Feeds distance-based consumable intervals.

### Validation

- Every reading (new **or edited**) is validated for monotonic increase: `previous ≤ value ≤ next` (by date). Out-of-bounds → rejected with a clear message.
- Editing a service event's reading recomputes that consumable's distance-based "due at" (no cascade).
- A conflict-resolution UI for the rare case of correcting a chain of readings is deferred — see [Feature ideas](10-feature-ideas.md).
- **Soft outlier guard**: once enough history exists (≈3 readings), warn when a new reading's increment is implausible relative to the recent trend (e.g. a factor-of-10 jump). A dismissible warning, not a block; the trend is time-normalized (km/day) over an adaptive rolling window, so a genuine usage change re-baselines instead of nagging. Algorithm details are implementation.

## Relationships (summary)

- User 1—* Vehicle (owner)
- User 1—1 Document (driver's license) — user-level
- Vehicle 1—* Event / Document / Issue / Consumable
- Document 1—1 (optional) Event
- Issue *—1 (optional) Event (service)
- Consumable *—* Event (service; reset on resolve)
- Odometer 1—* readings per Vehicle
