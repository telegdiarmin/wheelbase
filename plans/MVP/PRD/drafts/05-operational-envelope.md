# 5. Operational Envelope (Road Readiness)

A vehicle's status is derived from its lifecycle state, documents, issues, and the driver's license. This is the "dark cockpit" source: green confirmation when all is well, detail surfaced only when action is needed.

## Pending

A **pending** vehicle (acquired, registration not yet complete) is inside the envelope during the legal window — it is not yet flagged as a problem despite having no own forgalmi/törzskönyv.

- Window = registration due (acquisition + 15 days).
- After the window passes without completing registration, the vehicle escalates to **warning**.

## States (active vehicles)

### OK — all of:

- The user has a valid driver's license (user-level; applies to all their vehicles), **and**
- Vehicle has a valid registration certificate (with a non-expired MOT-test date), a registration card, valid insurance (KGFB), and taxes paid, **and**
- Vehicle has no issue more severe than **low**.

### Warning — any of:

- The user's driver's license expires within 30 days, **or**
- A vehicle document expires within 30 days, **or**
- A roadworthiness-relevant scheduled event (validity check, registration, MOT) has been **missed**, **or**
- The vehicle has a **medium** severity issue.

### Error — any of:

- The user's driver's license is expired, **or**
- A required vehicle document is expired, **or**
- The vehicle has a **high** severity issue.

## Notes

- The driver's license is user-level; its expiry affects **all** of that user's vehicles.
- The 30-day window is the default lead time — see [Reminders & notifications](06-reminders-and-notifications.md).
- The four "road readiness" signals are: **Registered** (registration certificate + card), **Insured** (KGFB), **Taxed** (gépjárműadó), **Inspected** (MOT-test date within the registration certificate).
