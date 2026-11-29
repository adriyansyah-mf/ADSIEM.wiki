# Endpoints

Agents, syslog devices and agent updates. Route: `/agents`, `/syslog`, `/agent-updates`.

## Agents

Route: `/agents`. Viewer can read. Admin can manage.

Header shows agent count, offline count, and "refreshes every 30 seconds".

- **Roll out update** (admin): shows how many agents are behind.
- **Deploy agent** (admin): see [Agent](Agent#installing).
- A warning banner appears when evidence upload is blocked. Review it there.
- **Search:** hostname, name, group or role. Filter chips: All, Needs attention, Isolated, Offline.

Table columns: endpoint, health, agent version, last seen, sensors, criticality and actions.

Health labels: Pending approval, Offline, Isolated, Throttled, Degraded (a sensor is off or config is not applied), Outdated, Healthy.

### Expanded row

- **Respond:** opens [Live response](Live-Response) for this agent.
- **Sources** (admin): [log sources](#log-sources).
- **Actions:**
  - approve a pending agent;
  - isolate the host, or lift isolation (with confirmation);
  - scan files: quick, full or custom paths;
  - view the uninstall token (recorded in the audit log).
- **Asset tier and role** editor (admin).
- **Evidence health** panel.
- **Firewall rules** (admin): see below.

### Log sources

Route: `/agents/:id/sources` (admin). Add a path such as `/var/log/auth.log` with a log type, enable or disable it, or remove it.

### Host firewall

Route: `/agents/:id/firewall` (admin). Rules have:

- action: block or allow;
- protocol: any, TCP, UDP or ICMP;
- direction: both, inbound or outbound;
- port, time-to-live in seconds, and a reason that appears in the audit log.

## Syslog devices

Route: `/syslog`. Viewer can read. Admin can manage.

For devices that cannot run an agent. Point the device at the server on port 514 (UDP or TCP, RFC 3164, RFC 5424 or CEF). Messages from unregistered addresses are dropped.

- **Register a device** (admin): name, address (IP or CIDR), and log type. Examples of log types: `fortigate_traffic`, `cef`, `suricata`, `zeek`, `linux_auth`. You can type your own.
- Table: name, address, log type, group (superadmin only), message count. Enable, disable or remove each device.
- **Unregistered senders** (superadmin only): a list of addresses that tried to send. One button fills the form with the address.

Networks broader than /16 (IPv4) or /48 (IPv6) need superadmin. A network can be registered only once across all groups.

## Agent updates

Route: `/agent-updates`. Viewer can read. Admin can manage.

"One target version per group, offered ring by ring. Agents install only signed releases."

- **Start a rollout** (admin): choose group, version, and the number of failures that pauses the rollout (`max_failures`, default 1).
- **Rollout card** for each group: the open ring, and buttons to pause or resume, retry, and stop updates.
- **Rings:**
  - ring 0: canary;
  - ring 1: early;
  - ring 2: everyone else.
- **Agents and rings:** set each agent's ring. States: updated, pending, installing, failed, stalled.
- **Signed packages:** file, version, platform, signing key and server check.

Process: set the target (it starts at ring 0), open ring 1, then ring 2. A rollout pauses itself if `max_failures` agents fail or stall. An agent stalls when it takes an update and then sends no heartbeat for 15 minutes.

Agents verify each package's ed25519 signature. Rollback means setting an older target version.
