# Overview (dashboard home)

The home page is the first screen after sign-in. Heading: "Security operations overview". Breadcrumb: Home / Overview.

## Controls

- **Window:** 24 hours, 7 days or 30 days.
- **Refresh** (icon).
- **Schedule report:** opens [Reports](Reports).
- **New case:** analyst and above. Opens a dialog.
- **Review new alerts:** opens the alert queue.

## Needs attention

These cards appear only when they apply:

- **Critical alerts with no owner:** "Assign to me" (analyst and above) and "Review".
- **Endpoints not reporting:** "See endpoints".
- **Evidence delivery blocked:** the group's evidence budget is full. "Check storage" opens Settings.

## KPI tiles

Each tile opens the filtered list it summarises.

- Open alerts.
- Critical alerts in the window.
- Mean time to acknowledge, with mean time to resolve.
- Endpoints reporting, as "x of y".

## Panels

- **Detections** per hour, 6 hours or day, as stacked bars.
- **Priority queue:** click an item to open the alert.
- **Top ATT&CK techniques:** links to [MITRE coverage](Threat-Intel#mitre-coverage).
- **Fleet health.**
- **Audit trail:** admin only.

## More analytics

- Severity distribution.
- Response trend (MTTR).
- Top source addresses.
- Analyst workload: links to [handover](Shifts).
- Recent activity: the latest five decoded events. Admin only.
- **Threat intelligence lookup:** pick an indicator type, enter a value such as `203.0.113.9`, and click "Look up indicator".

Metric queries refresh about every 60 seconds. They also refresh when a new alert arrives on the live connection.
