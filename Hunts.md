# Hunts

Threat hunting traces one indicator across alerts, endpoint events and file-integrity history, then has the AI summarise what it found. Viewer can read. Analyst and above can run hunts.

Route: `/hunts`. Retro-hunt is at `/retro-hunt`.

## Hunt library

Tabs: **Hunts**, **Retro-hunt (IoC sweep)**, **Watchlist** (`?view=watchlist`) and **Schedules** (`?view=schedules`).

Filters: Active, Concluded, All. Status labels: QUEUED, IN PROGRESS, CONCLUDED, FAILED.

## New hunt

Analyst and above. Choose an indicator type (IP address, hostname, username or file hash SHA-256), enter a value, and optionally a hypothesis of up to 4000 characters. Click **Start hunt**.

## Hunt workspace

- **Search summary** and a result timeline: time, type, what, host and source IP. Pin rows as findings.
- **AI summary** and recommended next steps.
- **Findings:** add and remove (analyst and above).
- **Hypothesis:** edit.
- **Conclude hunt:** verdict is Confirmed, Benign or Inconclusive, plus a conclusion. Confirmed needs a note. A concluded hunt can be reopened.
- **Run again.**

The hunt list refreshes about every 8 seconds. A running hunt is polled every 3 seconds.

## Watchlist

Add an entity by type and value, with a reason and an expiry: 7, 30 or 90 days, or never. Each row has Hunt and Remove.

## Schedules

Create a scheduled hunt with a name, indicator type, value, and an interval of 1 to 168 hours. Pause, resume or delete. The worker checks due schedules every 30 minutes.

## Retro-hunt

Route: `/retro-hunt`. Viewer can read. Searches stored logs for a new indicator, or runs one detection rule over the past.

- **Mode:** Indicator or Rule.
  - Indicator types: IP address, domain, file hash (MD5, SHA-1 or SHA-256), URL, or any text.
  - Rule mode: search for a rule, then choose it from the list.
- **Days back:** 1 to 365, default 30.
- **Raise alerts:** when on, creates one alert per host that saw the indicator.

Results list the hosts that saw the indicator, or "Not seen in the last N days."

A retro-hunt also starts automatically when an IP, domain or hash is added to the blocklist. This is controlled by `retro_hunt_on_block`.

Creating a retro-hunt needs `alerts:manage`. See [Users and Roles](Users-and-Roles#permissions-behind-the-roles).

Limits: 50 hosts per indicator, up to 200,000 log records scanned per rule run, and up to 500 matches.
