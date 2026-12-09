# 3. Events

Events are the log entries in a vehicle's history. Predefined event types ship by default; users can add custom events.

## Event types (semantics)

- **Validity check ("eredetvizsga")** is the authenticity/origin check typically held after an acquisition. It is a *specific* event, distinct from MOT and Inspection.
- **MOT ("műszaki vizsga")** is the mandatory periodic technical inspection. Its outcome affects the forgalmi's validity.
- **Inspection** is a *general* state check without repair (e.g. an A/C efficiency check) — a pass/fail result with no legal validity.

## Scheduling

- **Schedulable** (future appointment date + reminder; deadline derived): Validity check, MOT, Registration, Service, Administrative procedure, Inspection, Custom.
- **After-the-fact** (logged with a past date; not predictable): Purchase, Gift, Sell, Accident, Breakdown, Towing.

Scheduled events carry an **appointment date** (user-set) only; the deadline is derived — see [Documents & deadlines](04-documents-and-deadlines.md).

## Event statuses

- **scheduled** — appointment date in the future.
- **done** — reported after the appointment, with an outcome where applicable.
- **missed** — set **automatically** when the appointment date passes without a "done" report.
- **cancelled** — the user cancels the appointment.

Statuses move only one way in the MVP: a future event goes `scheduled → done/missed/cancelled`; a past event is logged **already done** (no retroactive missed/cancelled).

## Gated transitions

An event transitions to **done** only through a gated flow:

1. **Required-field check** — required fields and linked-object states must be correct; if missing/incorrect → warn (blocked).
2. **Assessment** (if the event type has one) — captures the outcome.
3. **Transition** — the event becomes done (if no assessment, transition directly).

**Gating (required fields + object states):**

- Dates are mandatory (an event cannot exist without them).
- **Workshop events** (validity check, MOT, inspection, service): **contractor** + **odometer reading** required; **cost** optional.
- **Service** additionally: all linked issues/consumables/parts must be **resolved** or **deferred**.
- The user can be the **contractor** (self-service).

## Assessments (outcome capture)

An **assessment** captures an event's **outcome** — the part that only exists after the event is done. Assessments are **building blocks**; a **wizard is a conditional chain of assessments** plus document forms.

- **`result` belongs to the assessment**, not the event's fields (though it is shown on the event).
- **General event fields** (editable, not assessment): name, description, notes, contractor, cost, odometer reading, dates, location.

| Event | Assessment captures |
|---|---|
| Validity check | result (pass/fail) + certificate no. + date |
| MOT | result (pass/fail); on pass → append validity date to the forgalmi history |
| Inspection | result (pass/fail) |
| Registration | produce forgalmi + törzskönyv |
| Administrative | document walkthrough (which changed → update each) |
| Service | document follow-up (e.g. a Certificate, if any) |
| Purchase / Gift / Sell / Accident / Breakdown / Towing | none |
| Custom | none in the MVP |

The exact UX of the document walkthrough is deferred to the design phase — see [Design questions](09-design-questions.md).

## Events and documents

An event is the only way to **create** or **change** certain documents; the user does not overwrite them directly.

| # | Type | Schedulable | Assessment | Documents produced / changed |
|---|---|---|---|---|
| 1 | Purchase | no | none | — (contract OOS) |
| 2 | Gift | no | none | — (contract OOS) |
| 3 | Sell | no | none | — |
| 4 | Validity check ("eredetvizsga") | yes | result + certificate | — (certificate no. + date are assessment fields) |
| 5 | MOT test ("műszaki vizsga") | yes | result; on pass → forgalmi | appends a validity date to the forgalmi history |
| 6 | Registration ("átírás") | yes | produce forgalmi + törzskönyv | forgalmi engedély + törzskönyv (törzskönyv pending delivery) |
| 7 | Administrative procedure | yes | document walkthrough | changes forgalmi/törzskönyv; may issue a Certificate |
| 8 | Accident | no | none | — |
| 9 | Breakdown | no | none | — |
| 10 | Towing | no | none | — |
| 11 | Inspection | yes | result | — (no document) |
| 12 | Service | yes | document follow-up | — (no document); may issue a Certificate (contractor) |
| 13 | Custom | yes | none | — |

## Service event

A service event is repair/maintenance work on a vehicle:

- Links **issues**, **parts**, and **consumables** — three collections the user can add/remove/edit directly.
- The user can list the **parts replaced**; common parts are predefined, but any custom part can be listed too.
- To mark the service **done**, all linked issues/consumables/parts must be **resolved** (replaced/fixed) or **deferred** (carried forward).
- Only **resolved** consumables reset (their interval restarts); **deferred** ones are **carried forward**.
- Only **resolved** issues are archived; **deferred** ones stay active on the vehicle.
- Captures **description + notes** and may issue a **Certificate** (contractor-issued compliance certificate) — see [Documents & deadlines](04-documents-and-deadlines.md).

## Disposal (sell / gift)

- A disposal flow ends a vehicle's active lifecycle — see [Flows](07-flows.md).
- Purchase / Gift are acquisition events; Sell / Gift (outgoing) are disposal events.
- Uses the previous-owner / next-owner fields.
