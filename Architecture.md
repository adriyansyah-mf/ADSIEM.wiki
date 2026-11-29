# Architecture

## Services

Defined in `docker-compose.yml` (project `siem-platform`).

| Service | Image or build | Role |
|---|---|---|
| postgres | `pgvector/pgvector:pg16` | Primary database: users, agents, alerts, cases, rules, policies, settings, SOAR, audit log, embeddings |
| redis | `redis:7-alpine` | Log stream `siem:logs`, queues, counters, caches, refresh-token state, UEBA models |
| elasticsearch | 8.15.3, single node | Every ingested log, one document each (`logs` index), alert IoCs, audit checkpoints |
| server-api | `server-api/Dockerfile` | FastAPI REST, WebSocket and SSE; runs the investigation and report schedulers |
| worker | `worker/Dockerfile` | Detection, AI, SOAR, feeds and maintenance loops. Health on port 8001 |
| syslog-receiver | worker image | Agentless syslog intake on UDP and TCP (default 514) |
| dashboard | `./dashboard` | React single-page app, served by its own nginx |
| nginx | `nginx:alpine` | Public reverse proxy. HTTP in dev, HTTP and HTTPS in prod |
| 9router | `decolua/9router` | OpenAI-compatible LLM router. All AI calls go through it |
| searxng | `searxng/searxng` | Web search for AI research |
| backup | pgvector image | `pg_dump` every 24 h |
| watchtower | `containrrr/watchtower` | Daily pull for labelled containers (9router only) |

Compose overrides:

- **Prod** (`docker-compose.prod.yml`): two replicas each of server-api and worker, resource limits, HTTPS on 443.
- **Dev** (`docker-compose.dev.yml`): publishes Postgres, Redis, Elasticsearch and the Vite dev server, hot reload, adds a lab attacker container.

## Where data lives

- **Postgres** holds configuration and state. Alerts keep an `event_id` that points to an Elasticsearch document. There is no foreign key to events.
- **Elasticsearch** holds all logs and decoded fields.
- **Redis** holds the ingest stream, the AI queue, the dead-letter queue, UEBA models and baselines, and refresh-token state. Redis is not backed up. It runs AOF only.

## Event flow

1. **Agent path.** The Go agent enrolls with an enrollment key, sends a heartbeat every 30 seconds, and ships logs in batches of up to 500 entries to `POST /api/ingest/v2/logs`, authenticated with `X-Agent-Token`.
2. **Syslog path.** The receiver accepts messages only from registered senders (`/api/syslog-sources`). Unknown senders are dropped, but the receiver remembers them for 7 days so you can register them.
3. **Consume.** The worker reads the stream in batches and does the following:
   - decodes the message with the decoder engine;
   - runs phishing-domain ML on DNS and web events;
   - evaluates Sigma rules, filtered by log source;
   - drops matches excluded by group policy;
   - creates alerts;
   - runs UEBA, behaviour baselines and the lateral graph, best effort;
   - writes the document to Elasticsearch.
   Detection runs before the Elasticsearch write, so an Elasticsearch outage delays search but not alerts. Failures go to a dead-letter queue and are retried.
4. **Alert creation.** Suppressions are checked first. A repeat of the same alert within 30 minutes increments `duplicate_count` instead of creating a new alert. Alerts below `ai_min_severity` start as `below_threshold`. Webhooks and email are sent, and the alert is pushed to the live WebSocket.
5. **AI triage.** A LangGraph pipeline enriches the alert with threat intel, UEBA context and retrieval over past cases and knowledge. It returns a verdict (`escalate`, `create_case`, `monitor` or `false_positive`), can raise severity based on threat-intel risk, and writes notes. It then creates or joins a case.
6. **Cases and response.** Case auto-assign runs, then SOAR playbooks and webhooks. SOAR runs execute in the background.

## Worker loops

- **Pipeline:** consume, adaptive concurrency, reload decoders and rules every 60 s, DLQ retry, stream maintenance, evidence dispatch and retention.
- **AI and response:** webhook retry, SOAR, AI analysis, AI backfill, AI retry, threat-intel lookups.
- **UEBA and hunting:** hourly snapshot and training, hunts, hunt scheduler (every 30 minutes), retro-hunts.
- **Upkeep:** agent monitor, daily maintenance, hourly Elasticsearch disk guard, audit checkpoint every 5 minutes, weekly digest, health probe.
- **Knowledge:** RAG indexing, SOP indexing, knowledge sync.
- **Feeds:** malware hashes (every 30 minutes), Tor exit list (every 6 hours), vulnerability intel and scans, web-block feeds.

On startup the worker loads the bundled decoders and Sigma rules. Seeding adds new files only and does not overwrite rules you have edited.

## Server startup

Under a Postgres advisory lock, the server creates tables, seeds settings, runs about 25 idempotent migrations, syncs built-in YARA rules, AI skills and the prevention pack, seeds the web allowlist, ensures the Elasticsearch index, and then starts the WebSocket listener and the schedulers.

## Security model in brief

- Humans use a JWT access token (15 minutes) and a refresh cookie. Sessions are described in [Users and Roles](Users-and-Roles).
- Agents authenticate with `X-Agent-Token`. The server stores only its SHA-256 hash.
- Multi-tenancy is by group. Every non-superadmin user, agent, policy, blocklist, roster and SOAR workflow belongs to one group.
- Login is rate limited to 5 attempts per minute. Refresh is limited to 30 per minute.
- The audit log is append-only and hash-chained. See [Admin and settings](Admin-and-Settings#audit-log).
