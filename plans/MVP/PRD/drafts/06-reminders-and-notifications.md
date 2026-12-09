# 6. Reminders & Notifications

## Channels

- **In-app** — non-optional. Surfaced on the all-vehicle dashboard and the vehicle-specific dashboard.
- **Email** — enabled by default; the user can turn it off in settings. Registration requires an email address.
- **PWA push** — to be considered for the future, if the platform supports it.

## Lead time

- Default **30 days** before expiration.
- The user can override it **per document** with an arbitrary value.

## Scheduled-event prompts

- After a scheduled event's appointment date passes, the app prompts the user to report the outcome.
- **Email**: sent once (if email notifications are enabled).
- **In-app**: a persistent warning that stays until the user reports the outcome or dismisses it.
- An event not reported becomes **missed** automatically (see [Events](03-events.md)).

## Event-linked documents

- When an event-linked document approaches expiry, the reminder directs the user to **schedule/add a new event** that extends validity (not to edit the document) — see [Documents & deadlines](04-documents-and-deadlines.md).

## Reminder actions

When a reminder fires, it offers the corresponding action if one exists:

| Reminder source | Offered action |
|---|---|
| Consumable due | schedule a **Service** event |
| Forgalmi (MOT) about to expire | schedule a **MOT** check |
| KGFB about to expire | warn only — file new insurance, then add the document |
| Tax (gépjárműadó) | warn only — pay, then add the document |
| Driver's license / passes | warn only — renew, then add the document |

## Odometer reminders

- Prompt for a reading on the last day of each month.
- A missed month remains an alert until dismissed or a reading is added — see [Domain model](02-domain-model.md).

## Technical implementation

- The notification/alerting service (scheduling, cron, delivery) is deferred to the TAR.
