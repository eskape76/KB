# Доработки сайта и виджета релизов (Декабрь 2026)

Сводка работ по публичному виджету актуальных релизов типовых 1С на [profaliance.ru](https://profaliance.ru) и связке DevOps → AdminVPS → Тильда.

## Архитектура

```
DevOps (connectorapi)
  ├─ download BINARY → startInitiative «web-releases publish»
  ├─ api GET /updates/publish (ручной прогон)
  └─ HTML + news → PUT HTTPS Basic → VPS 45.128.204.34
         └─ nginx /releases/ + /releases/news/{program}/{ver}.html
                └─ Тильда iframe на главной (T123)
```

| Что | Где |
|-----|-----|
| Тильда-проект | `profaliance`, id `4386254`, домен `profaliance.ru` |
| Блок виджета | record `6749304301` (T123), между баннером и блоком «С 2008 года…» |
| VPS | `45.128.204.34`, SSH key `~/.ssh/id_ed25519_adminvps` |
| Publish service | `ekarasev-publish.service` → `/usr/local/lib/ekarasev-publish/server.py` |
| Исходники виджета | [web-releases](file:///Users/eskape/Documents/Cursor/v8_ControlCenter/web-releases/) |

## DevOps / публикация

- Правила: `web-releases api /updates/publish` (`000000018`), initiative `web-releases publish` (`000000019`).
- После скачивания бинарника: шаг 8 в `update-api.1c.ru /download BINARY` — `startInitiative` publish (`wait=true`).
- Расписание initiative-джоба выключено (только по событию / вручную).
- Синхрон фрагментов без смены UID: [sync_publish_fragments_to_initiative.bsl](file:///Users/eskape/Documents/Cursor/v8_ControlCenter/web-releases/scripts/sync_publish_fragments_to_initiative.bsl).
- Для `devops` connectorapi **не** слать HTTP Basic (`env -u OFFICE_EKARASEV_PASSWORD …`).

## VPS / nginx

- Публичный индекс: `https://45.128.204.34/releases/` — `Cache-Control: no-cache, no-store, must-revalidate`.
- News: `/releases/news/{program}/{version_with_underscores}.html`, кэш версий **не** затирает соседние (две линии HRM).
- HTTPS LE shortlived на IP; сервис publish по Basic.

## Тильда (главная)

- Один заголовок «Актуальные релизы типовых 1С» в T123 (в DevOps HTML заголовка нет).
- Шрифт таблицы как у блока новостей: Roboto **18px / weight 300 / line-height 1.55**, antialiased.
- Fallback при недоступности VPS: «Загрузка релизов…» → сообщение + «Повторить» (~8 с); `postMessage` `web-releases` из HTML на VPS.
- Правки через **Tilda MCP** (см. [tilda-mcp.md](file:///Users/eskape/Documents/Cursor/knowledgebase/docs/tilda-mcp.md)).

## Исправления по пути

- Клик по релизу 404: в JS точки версии не заменялись на `_` (экранирование regex в BSL) → `.split('.').join('_')`.
- HRM 38 пропадал: cleanup на VPS удалял другие версии того же `program` → временно отключён; с 2026-12-11 снова включён с раздельными папками `HRM.38` / `HRM.39` (`/releases/news/HRM.38|HRM.39/{ver}.html`).

## Препрод (идея, не внедрено)

Business: до 5 сайтов. Вариант — второй проект на `*.tilda.ws` без своего домена; клон через MCP (`add_new_project` + `duplicate_page` / `move_page`).

## Связанные скрипты

- [seed_web_releases_publish_rule.bsl](file:///Users/eskape/Documents/Cursor/v8_ControlCenter/web-releases/scripts/seed_web_releases_publish_rule.bsl)
- [seed_web_releases_publish_from_binary.bsl](file:///Users/eskape/Documents/Cursor/v8_ControlCenter/web-releases/scripts/seed_web_releases_publish_from_binary.bsl)
- [run_web_releases_publish_initiative.bsl](file:///Users/eskape/Documents/Cursor/v8_ControlCenter/web-releases/scripts/run_web_releases_publish_initiative.bsl)
- [ekarasev_publish_server.py](file:///Users/eskape/Documents/Cursor/v8_ControlCenter/web-releases/scripts/ekarasev_publish_server.py)
- [mvp_setup_ekarasev_releases.sh](file:///Users/eskape/Documents/Cursor/v8_ControlCenter/web-releases/scripts/mvp_setup_ekarasev_releases.sh)
