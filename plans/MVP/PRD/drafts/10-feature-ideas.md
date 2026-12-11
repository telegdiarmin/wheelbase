# 10. Feature Idea Collection (Future)

Everything here is **out of scope for the MVP** and collected for future prioritization. Nothing is a commitment — it's a living backlog to triage before each planning cycle.

Items marked **(suggested)** came from the product owner; the rest are additions.

## Integrations

- **Calendar sync** *(suggested)* — sync events, deadlines and reminders to external calendars (Google Calendar, Apple Calendar, Outlook) via ICS/CalDAV.
- **Government data lookup (JSZP / NAV)** — fetch vehicle data by rendszám/alvázszám to autofill the forgalmi and check műszaki érvényesség online.
- **Document scanning / OCR** — photograph the forgalmi/törzskönyv and auto-extract its fields.
- **Reading by scanning** — photoraph odometer reading auto-extract the value.
- **Recall & safety notices** — manufacturer recall and termékvisszahívás alerts matched by VIN.

## Vehicle management

- **Purchase/gift/sale contract document** — track the adásvételi/ajándékozási szerződés as a document (currently OOS; contracts aren't required for roadworthiness).
- **Tire change alerts** *(suggested)* — seasonal tire-change reminders: static (preset date, e.g. winter tires by mid-November) and/or dynamic (weather-forecast triggered, e.g. below 7 °C).
- **Multi-user garage / sharing** — family garage, vehicle sharing, per-garage permissions, operator (*üzembentartó*) roles.
- **Co-ownership (társtulajdon)** — multiple owners on the törzskönyv.
- **Import / honosítás** — foreign-vehicle first registration flow (regadó, honosítás).
- **Condition-based maintenance** — dynamic service scheduling from odometer, usage and part condition (predictive wear).

## Finance

- **Expenses** *(suggested)* — running-cost tracking (service, repairs, insurance, tax, parking, tolls) with trends.
- **Fueling** *(suggested)* — refuel logging (liters, price, odometer) → consumption (l/100 km) and cost/km.
- **Total cost of ownership (TCO)** — cost aggregation, depreciation and cross-vehicle comparison.
- **Insurance helper** — KGFB price comparison at renewal and bonus-malus class tracking.
- **Resale valuation** — market-value estimate plus a selling checklist (with the Disposal flow).

## Reminders & automation

- **Push / SMS notifications** — beyond email and in-app (PWA push first).
- **Vignette & parking permits** — e-matrica (highway vignette) and zone-parking permit expiry reminders with purchase links.

## Analytics & reporting

- **Charts & reports** — maintenance history, cost trends, mileage over time.
- **Odometer history graph** — a line chart of all readings over time (each datapoint a reading).
- **Conflict-resolution UI for readings** — for the rare case where correcting a reading requires changing a chain of readings (e.g. an extreme typo), a UI listing the affected events to correct together. Simple edit-with-monotonic-validation is already in the MVP.
- **Trip / route log** — mileage and trip logging (useful for tax deduction).

## Platform

- **Data export / backup** — CSV/JSON export and GDPR data portability.
- **Offline mode** — full offline support with background sync.
- **Model comparison** — anonymous cost/maintenance benchmarking against other owners of the same make/model.

## Process

- Add ideas freely; no acceptance criteria here.
- Triage into the roadmap explicitly before any planning cycle.
