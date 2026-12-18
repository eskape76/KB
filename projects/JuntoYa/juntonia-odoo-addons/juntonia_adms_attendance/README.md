# juntonia_adms_attendance

Staging table for ZKTeco ADMS punches pulled from AdminVPS Outbox.

## System parameters

- `juntonia_adms.base_url` — e.g. `https://45.128.204.34`
- `juntonia_adms.token` — Bearer token from `/etc/zkteco-adms/api_token` on VPS
- `juntonia_adms.fetch_limit` — max files per cron run (default 50)

## Flow

1. Cron `ADMS: pull Outbox punches` every 1 minute
2. `POST /adms/outbox/fetch` → list of filenames
3. `GET /adms/outbox/<id>` per file → create `adms.punch.raw`
4. `POST /adms/outbox/ack` with ids → VPS moves files to Confirmed
