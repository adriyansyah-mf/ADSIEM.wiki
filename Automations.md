# Automations (SOAR)

Workflows that run when an alert or case event happens: enrich, branch, ask the AI, wait for an analyst, or act on an endpoint. Route: `/soar`, editor at `/soar/:id`.

Viewer can see the list. **Analyst** can open the list and run tests. **Admin** can create, edit, delete, enable and disable workflows.

## Workflow list

- Each workflow shows ENABLED or DISABLED, its trigger, its step count, when it was last edited, and an "OLD EDITOR" tag for legacy workflows.
- **+ New** (admin) creates a workflow from a name.
- Admin: enable or disable, and delete (with a confirmation that also removes run history).
- Analyst and above: **Test with an alert**, and **Open editor** (or **View workflow** for non-admins).
- **Approvals:** a banner shows runs waiting for approval, with Approve and Reject (analyst and above).
- **Recent runs** list on the right.

## Triggers

- Alert created.
- Alert triaged by AI.
- Case created.
- Alert linked to a case.
- Manual run only.

## Editor

Admin can edit. Everyone else sees a read-only view.

**Node types:**

- Trigger, If (branch), Enrich (threat intel), AI decide, Approval.
- Response: isolate host, unisolate host, block IP, unblock IP, kill process, quarantine file.
- Case and alert: create case, add note, set alert status, suppress, case evidence, block case IPs.
- Notify (webhook, Slack or Discord), HTTP request, alert event, log search, endpoint scan, threat hunt, block IOC.

**Toolbar:**

- **Validate.** Checks the graph.
- **History.** Restores an earlier version.
- **Run.** Type an alert ID or case ID, then Run now. You must save first, because runs use the saved version.
- **Save** (admin).

Side panel: the **Node** tab for editing a step, and the **Runs** tab to open runs, decide approvals with a comment, or cancel runs.

## Safety rules

- A graph has exactly one trigger, at most 50 nodes, and per-node retries up to 3.
- An AI decision cannot reach a gated action (for example, isolating a host) unless an Approval node sits upstream of it. Validation enforces this.
- HTTP nodes block cloud metadata addresses. Internal hosts are allowed only through `soar_http_allowlist`.
- Automatic blocks refuse private address ranges and anything broader than /16.

The list refreshes every 15 seconds, and every 2 seconds while a run is active.
