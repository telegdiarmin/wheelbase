# 6. Reminders & Notifications

## Channels

- **In-app** — non-optional. Surfaced on the all-vehicle dashboard and the vehicle-specific dashboard.
- **Email** — enabled by default; the user can turn it off in settings. Registration requires an email address.
- **PWA push** — to be considered for the future, if the platform supports it.

## Lead time

- Default **30 days** before expiration.
- User-configurable to an arbitrary value; scope (global vs per-document) is TBD — see [Remaining decisions](08-remaining-decisions.md).

## Scheduled-event prompts

- After a scheduled event's appointment date passes, the app prompts the user to report the outcome.
- **Email**: sent once (if email notifications are enabled).
- **In-app**: a persistent warning that stays until the user reports the outcome or dismisses it.
- An event not reported becomes **missed** automatically (see [Events](03-events.md)).

## Event-linked documents

- When an event-linked document approaches expiry, the reminder directs the user to **schedule/add a new event** that extends validity (not to edit the document) — see [Documents & deadlines](04-documents-and-deadlines.md).

## Odometer reminders

- Prompt for a reading on the last day of each month.
- A missed month remains an alert until dismissed or a reading is added — see [Domain model](02-domain-model.md).

## Technical implementation

- The notification/alerting service (scheduling, cron, delivery) is deferred to the TAR.
