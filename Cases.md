# Cases

A case is one investigation, usually one attacker's campaign. Viewer and above can read. Analyst and above can change things. Routes: `/cases`, `/cases/:id`.

## Case list

- **New case** (analyst and above). Title (up to 200 characters), severity and an optional "What is known so far".
- **Filters:** search (title or description), hostname, severity, status, time window. Clear filters when any are set.
- **Statuses:** Open, In review, Escalated, Resolved, Closed.
- **Columns:** severity, case summary with alert count and "AI-created" tag, status, assigned to ("You" for yourself), created, last activity. Group and Alert ID can be shown from the Columns menu.
- **Quick actions** (analyst and above): expand a row for Assign to me, Escalate to L2 and Close case.

The list refreshes about every 15 seconds.

### Auto-assign panel

Visible to analysts and above, in the "Case auto-assignment" section.

- **On or off chip.** On: new cases go to the available analyst with the fewest open cases. Off: new cases stay unassigned. Admins see a link to turn on **Case Auto-Assign** in Settings.
- **"I'm available for new cases"** is your own checkbox. Turn it off to skip yourself.
- **Per-analyst chips** show "name · N open". Suffixes: "away" (unavailable), "off shift" (rostered but not on shift now), "next" (gets the next case).
- **Warnings:**
  - "No analyst is on shift: new cases stay unassigned." Links to the roster.
  - "No analyst is available: new cases stay unassigned."

"Open" for fairness means open, in review or escalated.

#### How the pick is made

1. The analyst must be active, in the case's group, marked available, and either superadmin or holding `cases:manage`.
2. If the group has a shift roster, the analyst must also be on shift now.
3. The analyst with the fewest open cases wins. Ties go to the analyst whose newest open case is oldest, then by username.
4. A per-group lock stops two cases from landing on one analyst at the same moment.
5. If anything fails, the case is still created, unassigned.
6. A case note records why the analyst was chosen.

Auto-assign is off by default. Turn it on under Settings > Detection and cases > Case Auto-Assign. See [Shifts](Shifts) for how shifts limit it.

## Case detail

### Header

Title, severity, owner, alert and host counts, case age, and the "AI-created" tag.

Buttons:

- **Incident report:** creates a draft. See [Reports](Reports).
- **Run playbook** (analyst and above). Hidden for resolved or closed cases.
- **Assign to me** (analyst and above).
- **Escalate to L2** (analyst and above). Hidden for escalated, resolved or closed cases.
- **Move to next stage** (analyst and above).

### Stage tracker

Open, In review, Escalated, Resolved, Closed.

### Tabs

The current tab is kept in the URL (`?tab=`). The old Overview and Notes tabs now open Timeline.

- **Timeline:** post a note, and switch between list and attack graph. Entries are alerts, notes, AI events and system events. "Load older notes" pages back.
- **Evidence:** linked alerts. Accept an association, or detach one.
- **Relation graph:** entity graph, related cases, indicators and search intel. If the case was merged into another, a note says so.
- **Tasks:** title, due date and time, and "Assign to me". Assign, unassign and delete per task.
- **AI investigation:** see below.
- **Remediations:** tick IPs and hosts, choose a block duration of 1 hour, 24 hours or 7 days, and apply. Capped at 100 tasks (IPs times hosts).

### AI investigation

- **Investigate** starts the AI investigator. Cancel stops it while running. A button raises the budget by six more live-response runs, once per investigation.
- Sub-tabs: Activity, Queue, Evidence, Hypotheses, Debate and Chat (chat is available when idle).
- Pending AI actions can be approved or rejected, with an optional note.
- You can add hypotheses, pin evidence and queue a manual action.

The investigator reads the case, searches logs and runs read-only live-response artifacts. It never isolates, kills, quarantines or blocks anything. It only recommends those actions. Command execution is off by default. When it is set to approval, each command needs someone with `agents:manage` to approve it, except programs on the auto-approve list. Shells and interpreters always need approval.

Starting an investigation needs `cases:manage`.

### Side panel

- Summary so far, with a link to continue the investigation.
- Entities, linked alerts and an info card.
- Buttons for Mark in review, Resolve and Close (analyst and above).

### Closing a case

Resolving or closing a case does **not** change the status of its linked alerts. They stay as they were. Close the alerts yourself, or use their bulk actions.

## Campaign grouping

- A case is one attacker's campaign. Keys are attacker-controlled values: a public source IP, file hashes, and outbound IP, domain or URL. Hosts and users are never keys.
- An alert joins an open case that shares a key. Cases with a shared key can merge.
- An alert with no key joins its host's open case, if that case was opened within `case_host_campaign_days` (3).
- Excluded addresses (`case_ioc_exclusions`) never group alerts.
- Failed-only brute force from public IPs is rolled into one digest case per day.

AI case routing chooses between candidate cases and keeps the evidence for each link.
