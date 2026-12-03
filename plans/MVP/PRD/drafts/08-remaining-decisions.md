# 8. Remaining Decisions

Open PRD-level items (behavior, not UI).

## 1. Which events get a guided wizard

Confirmed as wizards:

- Register vehicle
- Disposal (sell / gift)
- MOT ("műszaki vizsga") — because it affects the registration certificate.

Collected for decision (wizard vs simple form):

- Purchase
- Gift (incoming / outgoing)
- Sell
- Origin check ("eredetvizsga")
- Registration ("átírás") — note: already part of the Register wizard; standalone?
- Administrative procedure
- Accident
- Breakdown
- Towing
- Inspection (general)
- Service
- Custom

## 2. Lead-time scope (minor)

The default 30-day lead time is user-configurable. Is it a **global** setting or **per-document**?

## Deferred to TAR

- Auth approach (own solution vs auth provider).
- Notification/alerting service implementation (scheduling / cron / delivery).
- PWA push notifications (future).
