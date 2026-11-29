# Reports

Incident reports, periodic summaries, schedules, and verification. Route: `/reports`. Viewer can read. Analyst and above can edit drafts. Admin finalizes incident reports.

## Incident reports tab

- Search by title or number. Filter by all, drafts or final.
- The preview panel has **Download PDF** (final reports only) and **Open** or **Edit draft**.

### Creating one

Open a case and click **Incident report**. Choose a language (Bahasa Indonesia or English), a classification (public, internal, confidential or restricted), an optional audience, and whether the AI writes the summary, analysis, impact and recommendations.

### Editor

Route: `/reports/incidents/:id`.

Editable fields: title, language, classification, priority (low, normal, high or urgent), audience, and sections for summary, assets and scope, analysis, impact, recommendations and conclusion. There is also a timeline, actions taken, indicators of compromise (type, value and note), and an evidence annex.

Buttons:

- **Save.**
- **Rebuild from the case:** replaces your edits.
- **Download PDF.**
- **Finalize** (admin): assigns a number such as `IR-2026-0001`, stores the PDF and locks the report.
- **Delete draft.**

Viewers open reports read-only.

## Periodic summaries tab

Pick a period: last 7 days, last 30 days, this month, last month, or custom dates. The page shows KPIs with change, alerts per day, exploited vulnerabilities still open, and notable high and critical cases.

**Download as PDF** asks for a language. Earlier generated reports are listed below.

## Schedules tab

Add a schedule with a name, a cadence (daily, weekly on a weekday, or monthly on day 1 to 28), an hour, and a language. Each run covers the period that just ended.

Row buttons: run now, pause or resume, and delete. Adding and editing need analyst and above.

> The page says email delivery is not available yet for these schedules.

## Verify a report

**Choose PDF** and the browser computes its SHA-256 hash locally and sends only the hash. A match means the file is exactly the finalized report.

## Contents

Alerts by severity, top rules, hosts, IPs and MITRE techniques, AI outcomes, time to acknowledge and time to resolve, cases, agents online, exploited vulnerabilities, and finalized incident reports. Ranges go up to 400 days and are compared with the period before.

The organization name (`org_name`) appears on PDFs.

A weekly digest email is sent when SMTP is configured.
