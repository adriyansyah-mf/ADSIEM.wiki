# Posture

Security posture, vulnerabilities and file integrity. Viewer can read.

## Security posture

Route: `/hygiene`.

- **Scan now** (admin): asks every agent for a fresh report.
- **Scan for vulnerabilities:** opens the vulnerabilities page.
- **Cards:**
  - posture score;
  - "Fix first", ranked by severity and reach;
  - vulnerabilities by priority;
  - file integrity over the last 24 hours;
  - CIS compliance.
- **Host cards** open a detail panel with Overview and Packages tabs. Packages can be filtered, and a "Vuln only" toggle is available.

Refreshes every 5 minutes.

## Vulnerabilities

Route: `/vulnerabilities`.

CVEs across the fleet, ranked by known exploitation (CISA KEV), EPSS score and CVSS.

- Priority: **Patch now** (exploited in the wild, per CISA KEV), High, Medium or Low.
- Search by CVE, package or host.
- Expand a CVE to see affected packages, fixed versions and the CISA due date.
- **Refresh data and rescan** (admin).

How it works: the worker downloads CISA KEV, FIRST EPSS and Microsoft security data daily. Every six hours it matches installed packages against OSV.dev for each distribution, and Windows builds against Microsoft fixes.

## File integrity

Route: `/fim`. Files and folders the agents watch, and every create, change, rename and delete under them.

- **Watch paths:** add a path, enable or disable it, or remove it.
- Filter events by type (create, modify, delete or rename) and by path.
- Auto-refreshes every 15 seconds.

Watch paths are sent to agents on their next heartbeat.
