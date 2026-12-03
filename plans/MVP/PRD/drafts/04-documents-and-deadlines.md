# 4. Documents & Deadlines

## Model

- Base fields: vehicle (when applicable), name (when applicable), description, valid-from date, expiration date, cost (informational).
- Documents resemble real-life documents (permissions, licenses, administrative).
- A document is normally linked to a vehicle; some documents are **user-level** (not tied to any vehicle).
- Key principle: **deadline ≠ event.** Documents carry deadlines (validity/expiration); acts are recorded as events with explicit dates. No predicted events.

## Types (draft)

- **Driver's license** — user-level document; its validity affects all the user's vehicles' roadworthiness.
- Registration certificate ("forgalmi engedély")
- Registration card ("törzskönyv")
- Highway pass
- Parking pass
- Insurance — KGFB, CASCO, other
- Tax ("gépjárműadó")
- Certificate
- Custom

## Recurring documents

Certain documents can be marked as **recurring**. Two recurrence modes:

1. **Fixed calendar date** — known in advance. Applies to **gépjárműadó** (annual, due April 15).
2. **User-set recurrence** — the recurrence base/period is not known ahead of time, so the user sets it (monthly, quarterly, annual, …). Applies to KGFB and other recurring insurances/passes.

- Recurring documents keep a **history** of validity periods (current + past).
- When a recurring document approaches expiry, the user is notified — see [Reminders & notifications](06-reminders-and-notifications.md).

## Event-linked documents & expiry

- Some documents are produced by an event (e.g. the registration certificate is issued/renewed by a registration event or an MOT test).
- When an event-linked document is about to expire, the user is warned to **schedule or add a new event** that extends its validity — not to edit the document directly.
- **A passed MOT auto-updates the forgalmi's validity date** from the MOT result.

## KGFB (clarified)

- KGFB is a **standalone document** (can be arranged by the user and edited later).
- It is a **prerequisite of registration**, so it is included in the Register vehicle wizard.
- It is a **recurring** document with a user-set recurrence.

## Derived deadlines

- **Registration** due = acquisition date + 15 days.
- **Origin check** due = before the registration deadline; its certificate is valid 60 days, single use.
- **MOT** due = the forgalmi's érvényesség date.
- **KGFB** = user-set recurrence; **gépjárműadó** = fixed April 15.

## Input validation

- Basic format validation of **rendszám** and **alvázszám** on the forgalmi entry (no OCR).

## Notes

- Architectural de-duplication of shared fields between *forgalmi engedély* and *törzskönyv* is deferred — see [Overview & scope](01-overview-and-scope.md).
