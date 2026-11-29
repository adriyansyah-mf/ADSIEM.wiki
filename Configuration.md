# Configuration

There are two places to configure AD-SIEM:

1. **Environment variables** in `.env`, read at startup. Use these for secrets, connection strings and infrastructure.
2. **Platform settings** in the dashboard at Admin and settings, stored in the database. Changes take effect within about 60 seconds and are written to the audit log. See [Admin and settings](Admin-and-Settings#settings).

## Environment variables that matter

**Core**

| Variable | Notes |
|---|---|
| `JWT_SECRET` | Required, at least 32 characters |
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `DATABASE_URL` | Database connection. Compose default password is `soc`, so change it |
| `REDIS_URL`, `REDIS_STREAM_KEY` (`siem:logs`), `REDIS_CONSUMER_GROUP` (`siem-workers`), `REDIS_MAXMEMORY` | Redis settings. Memory default 1536 MB |
| `ELASTICSEARCH_URL`, `ES_JAVA_OPTS` | Elasticsearch connection and heap (default 512 MB) |
| `LOG_LEVEL` | Logging verbosity |

**Access**

| Variable | Notes |
|---|---|
| `AGENT_ENROLLMENT_TOKEN` | Legacy global enrollment token. Used only when no per-key enrollment token matches. The literal `bootstrap-token` is ignored |
| `CORS_ORIGINS` | Comma-separated. Empty means same-origin only |
| `ALLOW_PRIVATE_WEBHOOK_TARGETS` | Default `false`. Keep it off unless you need webhooks to internal hosts |
| `REFRESH_COOKIE_SECURE` | Default `false`. Set `true` behind HTTPS |

**Sessions and agents (defaults)**

| Variable | Default |
|---|---|
| `ACCESS_TOKEN_EXPIRE_MINUTES` | 15 |
| `REFRESH_TOKEN_EXPIRE_DAYS` | 7 |
| `REFRESH_SESSION_HOURS` | 12 |
| `AGENT_HEARTBEAT_INTERVAL_SECONDS` | 30 |
| `AGENT_TOKEN_ROTATE_DAYS` | 30 |
| `AGENT_TOKEN_GRACE_HOURS` | 72 |
| `AGENT_UPDATE_PUBLIC_KEYS` | ed25519 public keys, comma-separated |

**Ingest and evidence**

| Variable | Default |
|---|---|
| `REDIS_STREAM_MAXLEN` | 2,000,000 |
| `INGEST_BACKLOG_LIMIT` | 1,000,000. Above this, agents that support it get HTTP 429 |
| `INGEST_RETRY_AFTER_SECONDS` | 30 |
| `EVIDENCE_INGEST_ENABLED` | `false`. Durable evidence journal |
| `EVIDENCE_GROUP_BUDGET_BYTES` | 1 GiB per group |

**AI**

| Variable | Notes |
|---|---|
| `NINEROUTER_BASE_URL` | Default `http://9router:20128/v1` |
| `NINEROUTER_API_KEY` | Fallback only. The `ninerouter_api_key` setting wins |
| `NINEROUTER_MODEL` | Default `combo` |
| `NINEROUTER_SEARCH_PROVIDER`, `SEARXNG_URL` | Default search is SearXNG |

**Worker**

| Variable | Default |
|---|---|
| `RELOAD_INTERVAL` | 60 s |
| `WEBHOOK_RETRY_INTERVAL` | 30 s |
| `MAX_WEBHOOK_ATTEMPTS` | 5 |
| `DLQ_MAX_ATTEMPTS` | 10 |
| `SYSLOG_PORT` | Host port, default 514 |
| `SYSLOG_QUEUE_SIZE` | 50,000 |
| `ES_SNAPSHOT_RETAIN_DAYS` | 14 |
| `ES_DISK_GUARD` | See [Retention](#retention-and-disk) below |

**Misc**

| Variable | Notes |
|---|---|
| `SOC_HQ_LAT`, `SOC_HQ_LON`, `SOC_HQ_LABEL` | Destination for attack paths on the command center map. Leave empty to hide the paths |
| `GEOIP_MAX_AGE_DAYS`, `GEOIP_MIRROR` | GeoLite2 database refresh |
| `WATCHTOWER_SCHEDULE` | Image update schedule for 9router |
| `VITE_API_URL` | Dashboard build-time API URL |

## Platform settings

Edited at Admin and settings. Secrets are masked after saving. Only keys that already exist in the database can be changed through the API.

Key groups, with defaults:

- **General:** `org_name` (shown on PDF reports).
- **AI analyst:** `ai_analyst_enabled` (on), `ai_min_severity` (`high`), `ai_confidence_threshold` (0.0), `ai_command_execution` (`off`, or `approval`), `ai_command_autoapprove`, `ninerouter_model` (`combo`), `investigation_model`, `investigation_debate_agents` (3), `investigation_debate_rounds` (2), `investigation_debate_model`, `searxng_url`, `yara_ai_generation` (`draft_only`).
- **Threat intel:** API keys for VirusTotal, AbuseIPDB, OTX, GreyNoise, Shodan, abuse.ch, PhishTank and MalwareBazaar. MalwareBazaar enrichment is off by default.
- **Known malware and IP:** `malware_feed_enabled` (on), `malware_feed_retention_days` (180), `malware_hash_action` (`detect`), `malware_hash_block_groups`, `malware_hash_learn_yara` (on), `ip_feed_tor_enabled` (on).
- **Vulnerabilities:** `vuln_intel_enabled` (on), `vuln_scan_enabled` (on), `vuln_scan_hours` (6), `vuln_msrc_months` (6).
- **Detection and cases:** `case_auto_assign` (off), `case_ioc_window_days` (7), `case_host_campaign_days` (3), `case_ioc_exclusions`, `bruteforce_digest_enabled` (on), `agent_log_silence_minutes` (240), `ueba_alerts_enabled` (off), `behavior_beacon_ignore`.
- **SOAR:** `soar_http_allowlist`.
- **Knowledge:** `knowledge_pat_enabled` (on) and `knowledge_pat_url`.
- **Email (SMTP):** `smtp_enabled` (off), `smtp_host`, `smtp_port` (587), `smtp_user`, `smtp_password`, `smtp_from`, `smtp_to`, `smtp_min_severity` (`high`).
- **Retention:** `retention_raw_logs_days` (30), `retention_events_days` (90), `retention_alerts_days` (180), `es_disk_guard_percent` (85), `es_disk_guard_keep_days` (3).
- **Retro-hunt:** `retro_hunt_on_block` (on), `retro_hunt_days` (30).

Some keys are read by the code but not seeded, so they are not in the settings list. They use code defaults and may need a database row before you can change them: `behavior_learning_hours` (72), `entity_risk_alert_threshold` (70), `agent_sensor_silence_minutes`, `assistant_reasoning_effort`, `shift_timezone` (`Asia/Jakarta`, written by the shift definitions page).

Settings validation:

- `ai_min_severity`: info, low, medium, high or critical.
- `case_auto_assign`: `true` or `false`.
- `investigation_debate_agents`: 0 to 6.
- `investigation_debate_rounds`: 1 to 3.

## Retention and disk

- **Daily purge** (first run 5 minutes after start): Elasticsearch logs older than the larger of raw-log and event retention (90 days by default). Closed or resolved alerts older than `retention_alerts_days` are deleted with their IoC documents. A value of 0 disables a purge.
- **Disk guard** (hourly): above `es_disk_guard_percent` (85%), it deletes the oldest days of logs, never touching the newest `es_disk_guard_keep_days` (3). This exists because Elasticsearch goes read-only at 95% disk use.
- **Stream trimming:** processed Redis stream entries are trimmed every minute.

## Notes for admins

- `docs/PROJECT_OVERVIEW.md` is out of date, and so is the `groq_*` seed in `db/init.sql`. Those rows are unused leftovers. LLM calls go through 9router.
- The README describes some of these as Settings-page items. If a key is missing from the Settings page, check the database.
