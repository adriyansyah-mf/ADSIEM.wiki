# Installation

## Requirements

- Docker 24 or newer.
- At least 4 vCPU and 8 GB RAM for the bundled stack.
- Free ports 80, 443 and 514.

## Server install

1. Copy the environment template and set the secrets:

   ```bash
   cp .env.example .env
   ```

   - `JWT_SECRET`: at least 32 characters. Generate with `openssl rand -hex 32`. The server refuses to start if it is empty, starts with `change-me`, or is too short.
   - `POSTGRES_PASSWORD`: also update `DATABASE_URL` to match.
   - `AGENT_ENROLLMENT_TOKEN`: legacy global enrollment token. Set your own value. The compose default is ignored by the server.

2. Create a TLS certificate at `nginx/certs/cert.pem` and `nginx/certs/key.pem`. A self-signed certificate must include a Subject Alternative Name and `basicConstraints CA:TRUE`.

3. Start the stack:

   ```bash
   docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build
   ```

4. Open `https://<server>`, sign in as `admin`, and change the password straight away. The initial account is seeded by `db/init.sql` with the superadmin role and the `default` group.

## Named domain and Let's Encrypt

The production nginx config includes a server block for a named domain using a Let's Encrypt certificate under `certs/letsencrypt/live/<domain>`. The domain is hardcoded in `nginx/nginx.prod.conf`. Edit it to your own domain before you deploy. Renewal is handled by `scripts/renew-letsencrypt.sh`. Reload nginx after a renewal.

## Agents need HTTPS

Agents must use `https://` URLs. If an agent is given `http://`, nginx answers with a 301 redirect. Go then turns the POST into a GET, and the server answers with 405 errors.

## Health checks

- `/health`, `/ready` and `/metrics` (Prometheus) are served by the API.
- The login page reads `/health` and shows which services are down.

## Backups

- Postgres: the `backup` service writes `pg_dump` files to `BACKUP_DIR/postgres`, every 24 hours by default, keeping 14. Run a one-off dump with `docker compose exec backup sh /usr/local/bin/backup.sh --once`.
- Elasticsearch: a snapshot repository at `BACKUP_DIR/elasticsearch`, with a daily policy at 01:30 UTC that keeps 14 days.
- Redis is not backed up.
- Copy backups off the host. Restore steps are in `docs/operations/backup-restore.md`.

## Updating the server

Rebuild and restart the stack with the same compose command. Migrations run automatically at startup.
