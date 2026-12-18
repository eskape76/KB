# zkteco-adms (AdminVPS)

Attendance PUSH / ADMS (iClock) receiver for SpeedFace-V5L + Outbox API for Odoo.

- Listen: `127.0.0.1:8101`
- Nginx: `/iclock/` (device), `/adms/` (Odoo Bearer API)
- Outbox punch JSON includes `name` (resolved from device USERINFO / OPERLOG)
- Users cache: `/var/lib/zkteco-adms/users.json`
- Odoo pulls Outbox itself (cron ~1 min) with Bearer token to `/adms/`
