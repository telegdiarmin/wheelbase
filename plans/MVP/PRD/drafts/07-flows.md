# 7. Flows

Flows and diagrams live on the Miro board; this file references them and captures the written spec.

## Register vehicle

- Miro diagram + description: https://miro.com/app/board/uXjVEOfshCE=/?moveToWidget=3458764691801571162
- Intake: vehicle type → acquisition type (**Purchase / Gift / Already-owned**; inheritance is deferred). The "User is owner?" step is dropped — every vehicle is owned by the current user.
- For **Purchase/Gift**: the vehicle starts **pending**, and the user records a **display name** and schedules the required events:
  1. **KGFB** (standalone document, prerequisite) — active from the acquisition date.
  2. **Validity check ("eredetvizsga")** (if required) — scheduled; due before the registration deadline; certificate valid 60 days, single use.
  3. **Registration (átírás)** — scheduled; due acquisition + 15 days.
- Registration completes (→ vehicle **active**) only when **KGFB is present and the validity check has succeeded**. On completion, the registration assessment produces the forgalmi + törzskönyv.
- If the prerequisite check fails or is never reported, registration stays blocked and the vehicle stays **pending** (retry or archive).
- For **Already-owned**: the vehicle starts **active** with the existing forgalmi.

## Login / registration

- Miro: https://miro.com/app/board/uXjVEOfshCE=/?moveToWidget=3458764691366668362

## Disposal (sell / gift) — to be added

- A flow to end a vehicle's active lifecycle: record the Sell/Gift event (next owner) and archive the vehicle.
- Mirror of the acquisition flow where applicable.

## Wizard vs assessment vs simple

- **Wizards** (conditional chains of assessments): Register vehicle (validity-check + registration), Disposal, MOT.
- **Single assessment** (no wizard): Validity check, Service, Administrative, Inspection — each uses one predefined assessment (see [Events](03-events.md)).
- **Simple events** (no assessment): Purchase, Gift, Sell, Accident, Breakdown, Towing.
- **Custom events**: no assessment in the MVP.
