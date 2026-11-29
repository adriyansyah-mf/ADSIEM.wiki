# Alerts

The alert queue. Viewer and above can read. Analyst and above can triage. Route: `/alerts`, detail at `/alerts/:id`.

## The queue

Saved views appear as tabs:

- **My queue**
- **Unassigned**
- **Critical and high**
- **All open** (default)
- **All statuses**
- **Suppressed:** alerts below the AI threshold.

**Save view** stores the current filters under a name in this browser only.

### Grouping

Group by:

- **Alert:** one row per alert.
- **Attack:** groups linked alerts into attack stories. Each group offers "open as case" and "assign to me".
- **Detection:** one row per rule.
- **Host.**

### Filters

- Filter box: title, host or IP.
- Severity.
- Time window: last hour, 24 hours, 7 days, 30 days or all time.
- Removable chips for status, hostname, source IP, search text and start time.

**Export CSV** exports every alert you can access, ignoring the filters.

## Statuses

`new`, `below_threshold`, `acknowledged`, `in_progress`, `resolved`, `closed`, `false_positive`. Alerts under `ai_min_severity` start as `below_threshold`. Metrics and handover count `new` and `in_progress` as open.

## Triage (analyst and above)

- **Bulk actions:** tick rows, then Acknowledge, In progress, False positive or Resolve.
- **Detail pane buttons:** Acknowledge (new alerts only), Escalate to case (becomes "Open case" once linked), Assign to me, Set status, Hunt, and Isolate host (only for alerts with an agent, with a confirmation).

Keyboard shortcuts on wide screens, in the ungrouped list: **J** next, **K** previous, **A** acknowledge the selected new alert.

The list refreshes about every 15 seconds.

## Detail page

Title shown as `ALR-XXXXXX`, with an "Open in queue" button. Four tabs:

- **Overview:** rule, event, UEBA anomaly, and the case panel to link or create a case. Also a suggestion to create a suppression rule for false positives, an ML false-positive button, an AI feedback widget, and notes.
- **Process:** the process tree.
- **Table:** every field, with copy and pivot-to-search buttons.
- **JSON:** the raw alert, with copy.

The overview also shows the AI triage assessment, with verdict and narrative, plus "Report incorrect verdict".

## Suppressions

Add a rule to hide matching alerts. Match types: IP address, hostname, user or rule title. Choose an optional reason and an expiry: never, 1, 7, 30 or 90 days. Analyst and above can add or remove suppressions.

> Creating a suppression needs `alerts:manage`, which no role has by default. Only superadmin can add one until that permission is granted. See [Users and Roles](Users-and-Roles#permissions-behind-the-roles).

## Deduplication

A repeat of the same alert within 30 minutes increments `duplicate_count` on the open alert instead of creating a new one.

## Related

- [Cases](Cases) for grouping alerts into investigations.
- [Search](Search) for the logs behind an alert.
- [Detection rules](Detection-Rules) for the rule that fired.
