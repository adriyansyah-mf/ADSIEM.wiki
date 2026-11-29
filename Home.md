# AD-SIEM Wiki

AD-SIEM is a self-hosted security information and event management platform. It ingests logs from Linux and Windows endpoints (the Go agent) and from syslog devices, runs Sigma detection rules, triages alerts with an AI analyst, groups alerts into cases, and offers SOAR playbooks, threat hunting, live response and endpoint protection.

## Start here

| If you want to... | Read |
|---|---|
| Understand how the pieces fit | [Architecture](Architecture) |
| Install the server | [Installation](Installation) |
| Tune settings and environment variables | [Configuration](Configuration) |
| Manage accounts and roles | [Users and Roles](Users-and-Roles) |
| Deploy and operate the endpoint agent | [Agent](Agent) |
| Learn the dashboard, page by page | See the sidebar |

## Dashboard pages

- [Overview](Overview) and [Command center](Command-Center)
- [Alerts](Alerts) and [Cases](Cases)
- [Shifts](Shifts): handover, roster, shift hours
- [Search](Search): log search, events, live events
- [Hunts](Hunts) and [Retro-hunt](Hunts#retro-hunt)
- [Entities and risk](Entities-and-Risk)
- [Threat intel](Threat-Intel) and [MITRE coverage](Threat-Intel#mitre-coverage)
- [Live response](Live-Response)
- [Automations (SOAR)](Automations)
- [Playbooks and knowledge](Playbooks-and-Knowledge)
- [Endpoints](Endpoints), [Posture](Posture), [Protection](Protection)
- [Detection rules](Detection-Rules)
- [Reports](Reports)
- [Admin and settings](Admin-and-Settings)

## Known gaps in this build

These are things that differ from what you might expect. Each one is also noted on the page where it applies.

- The login page shows a hardcoded "Demo access" button. It appears on every deployment. Remove it before any production use.
- There is no SSO, no self-service password reset, and no API keys for people. Humans sign in with a username, password and optional TOTP.
- Users and webhooks are deleted immediately with no confirmation.
- The Shift handover page uses fixed A, B and C shifts. It is separate from the configurable Shift hours and Roster.
- The `docs/PROJECT_OVERVIEW.md` file is out of date. It still mentions Postgres for events and Groq/NATS. This wiki and the code are the reference.
