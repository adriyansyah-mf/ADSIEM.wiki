# Users and Roles

## Signing in

- The login page takes a username and password. If the account has two-step verification (TOTP) turned on, a second screen asks for the 6-digit code.
- "Keep me signed in" keeps the session for 7 days on that browser. Without it, the session lasts 12 hours and ends with the browser.
- After 5 failed attempts in a minute, sign-in is blocked for a while. The page shows "Too many sign-in attempts."
- There is no SSO, LDAP or SAML, and no self-service password reset. Ask an administrator to reset an account.
- Sign out with the logout icon in the sidebar footer. This revokes the refresh token on the server.
- Every session and failed sign-in is recorded in the audit log.

> **Security note:** the login page has a hardcoded "Demo access" button that fills in a demo account. It appears on every deployment of this build. Remove it before production use, and change the initial admin password.

## Roles

Roles are ordered: viewer, analyst, admin, superadmin. A higher role includes everything below it.

| Role | What it adds |
|---|---|
| **viewer** | Read access to most pages: alerts, cases, search, hunts, dashboards, endpoints, rules and reports. Cannot change anything |
| **analyst** | Triage alerts, manage cases, run hunts, work in SOAR workflows (view), manage the IP blocklist and web protection |
| **admin** | Deploy and configure agents, policies, rosters, shift hours, settings, webhooks, the audit log, Log sources and Firewall, finalize incident reports |
| **superadmin** | User management, all groups (no group filter), syslog devices across groups, unregistered syslog senders |

Some pages show controls only to higher roles. Details are on each page in this wiki.

### Permissions behind the roles

These come from `db/init.sql` and the route checks.

| Role | Permissions |
|---|---|
| superadmin | Everything, and bypasses group scoping |
| admin | `agents:manage`, `rules:*`, `decoders:*`, `logs:read`, `alerts:read`, `alerts:update`, `cases:manage`, `cases:view`, `settings:manage` |
| analyst | `logs:read`, `alerts:read`, `alerts:update`, `cases:manage`, `cases:view` |
| viewer | `logs:read`, `alerts:read`, `cases:view` |

Notes:

- `users:manage` exists only for superadmin.
- `alerts:manage` is required to create suppressions and retro-hunts, but it is not seeded for any role. Only superadmin can use those actions until a database administrator grants it.
- The README says analysts can edit SOAR playbooks and manage web protection. The code requires `agents:manage` for both, and only admin and superadmin have it. Treat the code as correct.
- Permission-denied attempts are audited.

## Groups

Every user belongs to one group (default `default`). Agents, policies, blocklists, rosters, SOAR workflows and webhooks belong to a group too.

- A non-superadmin sees only their own group's data. Other groups' objects return 404, so their existence is not revealed.
- Superadmin sees all groups. The dashboard shows "All groups" in the sidebar.
- Entries with group `*` apply to every group.
- A non-superadmin user with no group is refused (403).

## Creating and deleting users

Superadmin opens Users and clicks New user. Fill in username, email, password, group and role. The default role is viewer.

The Users page has no edit, role-change or password-reset control in this build. To change a role or reset a password, a superadmin must use the API or the database.

Deleting a user in the Users table happens immediately, with no confirmation.

## Two-step verification (TOTP)

Each user manages their own TOTP under Admin and settings, in the Authentication section.

1. Click Enable MFA. Scan the QR code with an authenticator app.
2. Enter the 6-digit code to confirm.
3. From then on, sign-in asks for a code.

To turn it off, enter a current code. There is no administrator enforcement and no recovery codes in this build.

## Agent authentication

Agents do not use user accounts. They enroll with an enrollment key, which sets their group and whether they need approval. See [Agent](Agent).
