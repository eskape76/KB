# Snapshot 2026-12-04_pre-expand

Точка отката правила `web-releases api /updates/info` до UI-развёртки release info.

## Содержимое
- `seed_web_releases_rule.bsl` — seed, которым правило было записано
- `fragments/` — исходники фрагментов из репозитория
- `fragments_from_ib/` — фактические значения параметров правила из DevOps
- `rule_snapshot.json` — полный снимок правила из ИБ
- `page.html` — HTML-ответ страницы на момент снимка

## Откат
Прогнать `seed_web_releases_rule.bsl` из этой папки:

```bash
cd ~/Documents/Cursor/v8_SelfStorage_Acc
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 scripts/connectorapi_1c.py --profile devops --timeout 180 \
  code-file ~/Documents/Cursor/v8_ControlCenter/web-releases/snapshots/2026-12-04_pre-expand/seed_web_releases_rule.bsl
```

## Состояние на снимке
- все programName с binary=200
- платформа из configurationUpdateResponse.platformVersion
- без expand / React
