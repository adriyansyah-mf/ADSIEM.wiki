# Threat intel

Indicators of compromise, malware hashes and MITRE ATT&CK coverage. Viewer can read. Analyst and above can add indicators.

## Threat IoCs

Route: `/threat-iocs`. In-page tabs: Indicators, Malware hashes, MITRE coverage.

- **KPIs:** indicators, seen in 24 hours, blocked IPs, malware hashes.
- **Filters:** search (IP, domain, hash or URL), type, time window (24 hours, 7, 30, 90 days or all time), and sort (most recent or most matches).

### Adding indicators

Analyst and above. Paste text or upload a file. The format is detected automatically: plain text, CSV or STIX 2.x JSON.

**Preview** sorts each indicator into a destination:

- IP blocklist;
- web protection;
- malware hashes;
- not blockable.

For IP and web blocks, choose a reason and an expiry: 30 days, 90 days, a year, or never. Then commit.

### Indicator detail

- **Hunt** the indicator (see [Hunts](Hunts)).
- **Add to malware hashes** (SHA-256).
- **Block web** (domains and URLs).
- **Search events** (IPs).
- **Alerts** that carry the indicator.

### Feed health

Shows where indicators come from, with a link to Settings. Feeds include URLhaus, PhishTank, MalwareBazaar and the Tor exit list. Each needs its API key in Settings.

## Malware hashes

Route: `/malware-hashes` (also linked from Protection). See [Protection](Protection#malware-hashes).

## MITRE coverage

Route: `/mitre-heatmap`. The ATT&CK Enterprise matrix, coloured by enabled detection rules, or by detections seen in the window.

- Toggle between **Rule coverage** and **Detections**.
- Window: 7, 30, 90, 180 or 365 days.
- **Export Navigator layer** downloads a layer file for the ATT&CK Navigator tool.
- Refreshes every 120 seconds.
