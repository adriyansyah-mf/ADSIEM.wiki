# Entities and risk

Three pages for spotting risky users, hosts and movement. Viewer and above.

## Entity risk

Route: `/entity-risk`.

Risk adds up the alerts each host and user collected across every detection source. A score halves every 24 hours with no new alerts.

- **Filters:** users, hosts or all, and a minimum risk of any, 40+, 70+ or 90+.
- **Ranking table.** Click an entity for a breakdown: what makes up the score, and deviations from its baseline.

Scoring:

- Points per alert by severity: info 2, low 5, medium 15, high 30, critical 50.
- A bonus of 10 for each new MITRE tactic seen in the last 24 hours.
- Capped at 100.
- A `[Risk]` alert is raised when the score reaches 70 (`entity_risk_alert_threshold`) with at least two tactics. At most one per entity per 24 hours.

## Behavior analytics (UEBA)

Route: `/ueba`.

Ranks anomalous users, IP addresses, hosts and programs, then shows the evidence behind each score.

- **Filters:** entity type (users, IP addresses, hosts, programs) and minimum risk (all, 40+, 60+, 80+).
- **Detection model readiness** panel.
- **Entity detail:** a 30-day risk trend and recent anomalies.

Models are Isolation Forests, trained hourly per group. UEBA alerts are **off by default** (`ueba_alerts_enabled`). Anomalies and scores are still recorded on this page.

Guards: a 30-minute cooldown per entity, at least three anomalies before alerting unless one scores 0.9 or higher, and placeholder users such as `(invalid user)` are ignored.

## Lateral movement

Route: `/lateral`.

A graph of which host reaches which, from remote logins (SSH, Windows network logon, RDP) and connections to remote-admin ports (SSH 22, SMB 445, RDP 3389, WinRM 5985 and 5986, RPC 135). New paths in the window are flagged.

- **Window:** last hour, 24 hours, 7 days or 30 days.
- **Paths:** all or new only.
- Click a host to focus it. "Clear focus" removes the focus.
- Refreshes automatically every 60 seconds.

After the learning period (`behavior_learning_hours`, default 72), new paths, fan-out, and chains of the form A to B to C within two hours raise alerts.
