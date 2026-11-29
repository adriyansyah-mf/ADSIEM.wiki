# Detection rules

Sigma rules, the decoders that turn logs into fields, and rule quality. Viewer can read. Analyst and above can change rule levels and add rules.

## Detection rules

Route: `/rules`.

The header shows enabled and disabled counts, and the split between custom and SigmaHQ rules.

- **Import from SigmaHQ:** choose a ruleset (core, core+, core++, emerging threats or all rules), filter by level and status, or upload a release zip for servers with no internet access.
- **New rule:** write YAML.
- **Filters:** search (name, technique, ID or content), source (custom or SigmaHQ), status, level, and "needs attention".
- With filters on, **Enable all matching** or **Disable all matching** (with confirmation).

Detail pane:

- **Edit and test:** a YAML editor, and a test panel where you paste a decoded-fields JSON or a raw log line and run it.
- Enable or disable.
- **History:** restore an earlier version.
- Delete, with confirmation.

Correlation rules carry a CORRELATION tag.

How rules are loaded: the worker reloads rules every 60 seconds. Sigma rules support modifiers (contains, starts-with, ends-with, regex, base64, wide, windash and numeric comparison), boolean conditions, thresholds, suppression, correlation (event count, value count and temporal) and sequences. A rule using unsupported syntax is rejected when it loads.

The bundled rule set has about 250 files.

Importing never overwrites a rule you have edited. A new rule is enabled only if its level and status pass policy and a log source here can feed it.

## Rule quality

Route: `/rule-quality`. Viewer can read. Analyst and above can change a rule's level.

"Which rules make noise, which ones analysts keep closing as false positives, and how much suppressions hide."

- Period: 7, 30 or 90 days.
- Stats: enabled rules, rules that fired, alerts, and alerts closed as false positives (with percentage).
- Table: rule, level, alerts, alerts per day, false positive share, untriaged, suppressed, and last alert.

Advice thresholds: noisy above 50 alerts a day, mostly false positive at 80%, ignored at 90% (with at least 20 alerts), and at least five alerts triaged before any advice is given.

## Decoders

Route: `/decoders`. Viewer can read. Analyst and above can change.

Parsers that turn raw log lines into fields that rules can match.

- Table: name, log type, priority and enabled state. **New decoder** takes YAML.
- **Test panel:** paste a raw log and run it.

Four decoder types: regex, key-value, JSON and CEF. There are 141 bundled decoders covering Linux auth, sudo, ssh, auditd, iptables, Windows Security, System, PowerShell, Sysmon and ETW, Apache, Nginx, PHP, MySQL, Postfix, FortiGate, Suricata, Zeek, CEF and the agent's own detections.
