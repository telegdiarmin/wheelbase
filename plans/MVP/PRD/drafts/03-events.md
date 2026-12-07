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

## Event statuses (scheduled events)

- **scheduled** — appointment date in the future.
- **done** — reported after the appointment, with an outcome where applicable.
- **missed** — set **automatically** when the appointment date passes without a "done" report.
- **cancelled** — the user cancels the appointment.

## Assessments (reusable building blocks)

An **assessment** is a reusable unit that captures an event's **outcome** and updates dependent objects. Assessments are **building blocks**, alongside **objects** (events, documents); a **wizard is a conditional chain of assessments** plus document forms.

- **General event fields** (editable on every event, not assessment-specific): name, description, notes, contractor, cost, odometer reading, date/appointment date, location.
- An **assessment captures the outcome** — the part that only exists after the event is done.

| Event | Assessment (outcome) |
|---|---|
| Validity check (eredetvizsga) | pass/fail (certificate number + date are event fields, not a document) |
| MOT | success/fail — on success, **appends a new validity date** to the forgalmi's history |
| Inspection | pass/fail (no document effect) |
| Registration | produces forgalmi + törzskönyv (nothing else; the documents' fields come from the wizard's forms) |
| Administrative | **Document alteration** — walk through the known documents, ask which changed, update each, and link it to the event as "edited" |
| Service | issues resolved + consumables reset + parts |
| Purchase / Gift / Sell / Accident / Breakdown / Towing | none |
| Custom | none in the MVP |

- **Trigger**: an assessment opens when the event's appointment date passes and it is not reported; the user can also reopen/assess manually from the event.
- The exact UX of the document-alteration walkthrough is deferred to the design phase — see [Design questions](09-design-questions.md).

## Events and documents

An event is the only way to **create** or **change** certain documents; the user does not overwrite them directly.

| # | Type | Schedulable | Assessment | Documents produced / changed |
|---|---|---|---|---|
| 1 | Purchase | no | none | — (contract OOS) |
| 2 | Gift | no | none | — (contract OOS) |
| 3 | Sell | no | none | — |
| 4 | Validity check ("eredetvizsga") | yes | pass/fail | — (certificate number + date are event fields) |
| 5 | MOT test ("műszaki vizsga") | yes | forgalmi update | appends a validity date to the forgalmi history |
| 6 | Registration ("átírás") | yes | produces forgalmi + törzskönyv | forgalmi engedély + törzskönyv (törzskönyv pending delivery) |
| 7 | Administrative procedure | yes | document alteration | changes forgalmi/törzskönyv; may issue a Certificate |
| 8 | Accident | no | none | — |
| 9 | Breakdown | no | none | — |
| 10 | Towing | no | none | — |
| 11 | Inspection | yes | pass/fail | — (no document) |
| 12 | Service | yes | service | — (no document); may issue a Certificate (contractor) |
| 13 | Custom | yes | none | — |

## Service event

A service event is repair/maintenance work on a vehicle:

- Links **issues** and **consumables**; they appear as a todo list adjacent to the service event.
- The user can list the **parts replaced**; common parts are predefined, but any custom part can be listed too.
- Once the service event's date is past, the app prompts the user to revisit it and mark the issue/consumable list as **done**.
- Only **resolved** consumables reset (their interval restarts); unresolved ones are **carried forward**.
- Only **solved** issues are archived; otherwise they stay active on the vehicle.
- Captures **description + notes** and may issue a **Certificate** (contractor-issued compliance certificate) — see [Documents & deadlines](04-documents-and-deadlines.md).

## Disposal (sell / gift)

- A disposal flow ends a vehicle's active lifecycle — see [Flows](07-flows.md).
- Purchase / Gift are acquisition events; Sell / Gift (outgoing) are disposal events.
- Uses the previous-owner / next-owner fields.
