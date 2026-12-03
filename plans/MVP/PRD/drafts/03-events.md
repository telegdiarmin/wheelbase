# 3. Events

Events are the log entries in a vehicle's history. Predefined event types ship by default; users can add custom events.

## Semantics: MOT vs Inspection (clarified)

- **MOT ("műszaki vizsga")** is a *specific, regulated* predefined event type: the mandatory periodic technical inspection that (re)validates the registration certificate's technical validity.
- **Inspection** is a *general* predefined event type: any action that checks the vehicle's state without repair (e.g. an A/C efficiency check). It produces a result (pass/fail) but carries no legal validity.

## Scheduling

- **Schedulable** (future appointment date + reminder; deadline derived): Origin check, MOT, Registration, Service, Administrative procedure, Inspection, Custom.
- **After-the-fact** (logged with a past date; not predictable): Purchase, Gift, Sell, Accident, Breakdown, Towing.

Scheduled events carry an **appointment date** (user-set) only; the deadline is derived — see [Documents & deadlines](04-documents-and-deadlines.md).

## Event statuses (scheduled events)

- **scheduled** — appointment date in the future.
- **done** — reported after the appointment, with a result where applicable.
- **missed** — set **automatically** when the appointment date passes without a "done" report.
- **cancelled** — the user cancels the appointment.

## Result

A `result` (pass/fail) applies to **Origin check**, **MOT**, and **Inspection**. Registration, Service, and Administrative events carry no pass/fail result.

## Predefined event types

| # | Type | Schedulable | Result | Notes |
|---|---|---|---|---|
| 1 | Purchase | no | — | acquisition |
| 2 | Gift | no | — | acquisition/disposal |
| 3 | Sell | no | — | disposal |
| 4 | Origin check ("eredetvizsga") | yes | pass/fail | prerequisite of registration |
| 5 | MOT test ("műszaki vizsga") | yes | pass/fail | auto-extends forgalmi validity on pass |
| 6 | Registration ("átírás") | yes | — | completes → vehicle active |
| 7 | Administrative procedure | yes | — | |
| 8 | Accident | no | — | |
| 9 | Breakdown | no | — | |
| 10 | Towing | no | — | |
| 11 | Inspection | yes | pass/fail | general state check |
| 12 | Service | yes | — | links issues + consumables |
| 13 | Custom | yes | optional | user-defined |

## Service event

A service event is repair/maintenance work on a vehicle:

- Links **issues** and **consumables**; they appear as a todo list adjacent to the service event.
- The user can list the **parts replaced**; common parts are predefined, but any custom part can be listed too.
- Once the service event's date is past, the app prompts the user to revisit it and mark the issue/consumable list as **done**.
- Only **resolved** consumables reset (their interval restarts); unresolved ones are **carried forward**.
- Only **solved** issues are archived; otherwise they stay active on the vehicle.

## Disposal (sell / gift)

- A disposal flow ends a vehicle's active lifecycle — see [Flows](07-flows.md).
- Purchase / Gift are acquisition events; Sell / Gift (outgoing) are disposal events.
- Uses the previous-owner / next-owner fields.
