# Admin and settings

Four pages for administrators. They sit at the bottom of the sidebar.

## Settings

Route: `/settings`. **Admin** and above.

Every change takes effect within 60 seconds and is written to the audit log.

Sections are chosen with `?section=`:

- **Organization:** General, Users and roles (link for superadmin), Authentication.
- **Platform:** AI analyst, Threat intel and enrichment, Detection and cases, Data and retention, Agent policies (link), Integrations (link).
- **Governance:** Audit log (link), and Other.

Each setting has a label, a hint, a control and a Save button.

- Secret values show as masked. Enter a new value to change one.
- Fixed-choice settings use drop-downs.
- Model settings load the list of models from 9router.
- Save is disabled for empty values, except where empty is allowed.

Settings you will probably change first:

- **General:** organization name, shown on PDF reports.
- **AI analyst:** the 9router API key and combo, and the minimum severity for AI triage.
- **Threat intel:** API keys for VirusTotal, AbuseIPDB, OTX, GreyNoise, Shodan, abuse.ch, PhishTank and MalwareBazaar.
- **Detection and cases:** Case Auto-Assign, case grouping windows, and UEBA alerts.
- **Email:** SMTP host, port, sender, recipient, credentials and minimum severity.
- **Data and retention:** how long to keep alerts, events and raw logs (0 keeps forever).

Settings are described in more detail in [Configuration](Configuration#platform-settings).

## Authentication (your own account)

Under Settings, Authentication. Turn two-step verification (TOTP) on or off for your own account. See [Users and Roles](Users-and-Roles#two-step-verification-totp).

## Users

Route: `/users`. **Superadmin** only.

- **New user:** username, email, password, group and role.
- Table: username, email, role, group, and whether the user is online.
- Delete is immediate, with no confirmation.
- There is no edit, role-change or password-reset control in this build.

## Integrations (webhooks)

Route: `/webhooks`. **Admin** only. The page heading is "Webhooks".

Endpoints that receive alerts as they are raised.

- **New webhook:** name and URL.
- Table: name, URL, enabled state, and delete.
- Delete is immediate, with no confirmation. There is no edit or test control in this build.

Webhook formats on the server: default, Jira and ServiceNow. Discord is detected from its URL. Delivery retries with backoff, and the URL is checked against the internal-address guard unless `ALLOW_PRIVATE_WEBHOOK_TARGETS` is on.

## Audit log

Route: `/audit-logs`. **Admin** only.

"Append-only and hash-chained: who did what, from where, and whether it worked."

- **Export CSV** (up to 50,000 rows).
- **Integrity banner:** "Chain intact" or "Chain broken", with the Elasticsearch checkpoint status. Checked every five minutes. **Check again** runs it now.
- **Filters:** search, user, IP address, result (any, success, failure or denied), time window, and a quick button for failed logins and errors.
- Expand a row to see the full entry. Failed sign-ins record a reason: unknown user, disabled account, bad password or bad MFA code.

Tamper evidence: database triggers make the table append-only and chain each entry by SHA-256. The worker copies the newest hash to Elasticsearch every five minutes, so deleting the newest rows is also detected.
