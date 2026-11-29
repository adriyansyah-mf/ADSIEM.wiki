# Agent

The AD-SIEM endpoint agent is written in Go. It runs on Linux and Windows and sends telemetry, enforces protection policy and carries out response actions on the host.

**Current version:** 1.37.0. Release packages are built by the `agent-release.yml` workflow as signed deb, rpm and MSI packages.

## Installing

### Deploy from the dashboard

Admins use Endpoints > Agents > **Deploy agent**:

1. Choose the operating system (Linux DEB, Linux RPM or Windows) and version.
2. Enter the server address as the host reaches it. Optionally set an agent name and tell the agent to trust the server's certificate if it is self-signed.
3. Create an enrollment key: a label, a maximum number of agents, and an expiry in days.

The wizard produces a single install command.

### Windows MSI properties

`SERVER_URL`, `ENROLLMENT_KEY`, `AGENT_NAME`, `ENABLE_AUDITING`, `UNINSTALL_TOKEN`, `SAFE_MODE`.

### Linux

Use `siem-agent-configure` with `--server`, `--key` and `--name`.

## Where things live

| | Linux | Windows |
|---|---|---|
| Config | `/etc/siem-agent/config.yaml` | `%ProgramData%\SIEMAgent` |
| State | `/var/lib/siem-agent` | `%ProgramData%\SIEMAgent` |
| Logs | journald | `agent.log`, rotated at 50 MiB |

If the agent is started without `-config`, it reads `config.yaml` from the current working directory.

## Enrollment and approval

- An enrollment key sets the group, how many agents it can enroll (blank means unlimited), an expiry, and whether agents need approval.
- An agent that needs approval shows as **Pending**. Its logs are dropped and it receives no tasks until an admin approves it.
- Re-enrolling a hostname reuses the existing record, but only after the old agent has been silent for two minutes.

## Authentication and tokens

- Agents send their token in the `X-Agent-Token` header. There is no mutual TLS.
- The server stores only a SHA-256 hash of each token.
- Tokens rotate every 30 days, on an admin request, or when the server asks. The previous token keeps working for 72 hours.

## Talking to the server

- **Heartbeat:** every 30 seconds to `POST /api/ingest/heartbeat`. The reply carries the config version, log sources, FIM paths, tasks, policy version, rule hashes and update offers.
- **Logs:** batches of up to 500 entries to `POST /api/ingest/v2/logs`.
- **Policy:** polled every minute from `/api/ingest/policy`. The policy covers prevention, YARA, ransomware, script, ML and IOA scanning, USB, DNS sinkhole, exclusions and more.
- **Overlay config:** the agent accepts local config overrides only from a whitelist.

## What it watches

- **Telemetry:** eBPF on Linux; ETW and AMSI on Windows.
- **File integrity monitoring:** sends events to `/api/fim`. Paths are set per group.
- **Web protection:** blocks domains by hosts file, a block page, a local certificate authority, a DNS sinkhole and browser policy.
- **Malware hashes:** checks each file against the known-malware set.
- **Prevention:** BPF LSM or fanotify on Linux, WDAC on Windows.
- **YARA:** pure-Go engine. Scans on access and during scheduled scans.
- **Static ML:** scores unknown files.
- **Ransomware:** canary files and rollback.
- **USB:** device control with an allow list.
- **Scheduled scans:** quick and full scans.

## What it does when told

- **Firewall:** nft on Linux, netsh on Windows.
- **Isolation:** cuts the host off the network. Isolation releases automatically after 60 minutes.
- **IP IoC:** drops or reports traffic to listed addresses, depending on policy.
- **Live response:** runs artifacts and flows. Command execution needs approval.
- **Hygiene:** runs every 5 minutes and reports posture.

## Updates

- Updates are signed with ed25519. The agent verifies each package against its built-in keys.
- Rollout rings are controlled entirely on the server. See [Endpoints](Endpoints#agent-updates).

## Buffering and evidence

- If the server is unreachable, the agent buffers logs locally and spills to disk when the buffer is full.
- Evidence mode is off by default.

## Uninstalling

Each agent has an uninstall token, which the admin can view on the Endpoints page. The view is recorded in the audit log.

- On Linux, the uninstall token is set with `SIEM_UNINSTALL_TOKEN`.
- On Windows, the service is locked with an SDDL. The `anti_tamper.unlock_service` setting controls this.

## Known differences in the agent

These came from reading the code against its comments. Check them before you rely on any of them.

- If no bootstrap token is set, the agent falls back to the literal string `bootstrap-token`.
- The validator for `etw.disabled_events` does not match what its comment says.
- The packaged config comment says only `buffer_size` can be changed by an overlay. The overlay code allows more keys than that.
