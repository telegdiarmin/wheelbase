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
- Insurance — KGFB, CASCO, or any user-named type (no fixed list)
- Tax ("gépjárműadó")
- Certificate — a compliance certificate issued by an authority (via an Administrative event) or a contractor (via a Service event) for a vehicle alteration, e.g. window-tint film (fólia), towbar (vonóhorog), LPG/CNG conversion, color change, tuning parts.
- Custom

## Recurring documents

Certain documents can be marked as **recurring**. Two recurrence modes:

1. **Fixed calendar date** — known in advance. Applies to **gépjárműadó** (annual, due April 15).
2. **User-set recurrence** — the recurrence base/period is not known ahead of time, so the user sets it (weekly, monthly, quarterly, semi-annual, annual, or a custom N days/months/years). Applies to KGFB and other recurring insurances/passes.

- Recurring documents keep a **history** of validity periods (current + past).
- When a recurring document approaches expiry, the user is notified — see [Reminders & notifications](06-reminders-and-notifications.md).

## Expiry notifications

- **Every document** with an expiration date notifies the user when it approaches expiry — regardless of whether it is linked to an event.
- **Event-linked documents**: when approaching expiry, the warning directs the user to **schedule/add a new event** that extends its validity (not to edit it directly).
- **Event-linked documents are read-only for the user** — they change only via the producing event, never by direct editing.
- **Standalone documents**: when approaching expiry, the user renews/extends the document directly.
- **A passed MOT appends a new validity date to the forgalmi's history** — the forgalmi keeps a history of validity dates, never a single overwritten value.

## Pending delivery

- Some documents are not immediately available after the producing event and are **pending delivery** until the user confirms receipt — e.g. the **törzskönyv**, sent by post and can take 2–3 weeks.
- The törzskönyv is not a prerequisite of roadworthiness, but is required to sell the vehicle.

## KGFB (clarified)

- KGFB is a **standalone document** (can be arranged by the user and edited later).
- It is a **prerequisite of registration**, so it is included in the Register vehicle wizard.
- It is a **recurring** document with a user-set recurrence.
- Its coverage start can be dated **later** than the acquisition, but never **earlier**.

## Derived deadlines

- **Registration** due = acquisition date + 15 days.
- **Validity check** due = before the registration deadline; its certificate is valid 60 days, single use.
- **MOT** due = the forgalmi's érvényesség date.
- **KGFB** = user-set recurrence; **gépjárműadó** = fixed April 15.

## Input validation

- Basic format validation of **rendszám** and **alvázszám** on the forgalmi entry (no OCR).

## Notes

- Architectural de-duplication of shared fields between *forgalmi engedély* and *törzskönyv* is deferred — see [Overview & scope](01-overview-and-scope.md).
