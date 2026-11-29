# Shifts

Shifts cover three things: the handover between shifts, who is rostered to work when, and the shift hours that define the rota. Route prefix: `/handover`, `/shifts/roster`, `/shifts/hours`.

## How shifts affect case assignment

- Auto-assign must be turned on in Settings (see [Cases](Cases#auto-assign-panel)).
- Until a roster exists, shifts do not limit assignment. Every available analyst is eligible.
- Once anyone is rostered, only analysts on shift now are eligible for new cases.
- If nobody is on shift, new cases stay unassigned.

The roster and the auto-assign panel show the same state.

## Shift handover

Viewer and above. Route: `/handover`.

> The handover page uses fixed shifts: A is day 07:00 to 15:00, B is evening 15:00 to 23:00, C is night 23:00 to 07:00, in browser local time. These are **not** linked to the configurable shift hours. Use the roster for real assignment.

What the page shows:

- **KPI strip:** alerts this shift (with open count), cases opened (with critical count), cases closed, mean time to acknowledge over the last 24 hours, and escalated cases.
- **Carry-over items:** up to 15 open, in-review or escalated cases, plus up to 10 unassigned critical or high alerts, sorted by severity. Columns: item, state, next action, and "Hand to". Changing "Hand to" reassigns the owner.
- **Notes for the incoming shift.**
- **Previous handovers:** the last 20.
- **Submit for sign-off** (analyst and above). It needs notes, and stores the shift label and summary.
- Sidebar cards: sign-off for outgoing and incoming, and notable events this shift. Admins see audit entries here. Others see critical and high alerts.

## Roster

Route: `/shifts/roster`. Viewer can read. **Admin** can edit.

- **On shift now:** the current time and timezone, plus one chip per person on shift, or a notice that no roster is set or nobody is on shift.
- **Every week:** one row per analyst in the group. Columns Monday to Sunday, each a drop-down of shift names or a dash. Analysts marked unavailable show an "away" tag. Admins also get a "Mon to Fri" fill control.
- **Exceptions on a date:** replaces one person's shift for one date. Use it for a swapped shift or a day off. Admins add exceptions with analyst, date, and "Works" (day off or a shift), then Add.
- **Save roster** and **Discard changes** (admin). Saving also refreshes the auto-assign data.

An empty roster turns shift limits off.

Non-admins see "Only an admin can change the roster." and the inputs are disabled.

## Shift hours

Route: `/shifts/hours`. **Admin** only.

- **Timezone:** suggestions are Asia/Jakarta, Asia/Makassar, Asia/Jayapura and UTC. Free text is allowed.
- **Shifts table:** name (up to 50 characters), start, end and length. A "past midnight" chip shows when a shift crosses midnight. Each row has a remove button.
- **Use 3 × 8 hours** preset: Day 07:00 to 15:00, Evening 15:00 to 23:00, Night 23:00 to 07:00.
- **Add shift:** up to 12 shifts per group.
- **Save shift hours** and **Discard changes.**

Validation messages:

- "Every shift needs a name."
- "Shift names must be different."
- "A shift needs different start and end times."

Removing a shift also removes it from the roster. The page warns you before you save.

## Rules the server enforces

- Up to 12 shifts per group. Names are unique within a group.
- Shift times are wall-clock times in the platform timezone (`shift_timezone`, default Asia/Jakarta). An end at or before the start means the shift runs past midnight.
- The roster has weekly entries (one shift per person per weekday) and date entries (replace the weekly shift for one day, or mark a day off). One entry per person per date.
- Only analysts in the group can be rostered.
- Deleting a shift deletes its roster rows.
- All changes are written to the audit log.
