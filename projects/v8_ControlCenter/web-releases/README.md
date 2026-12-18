# web-releases — HTML-страница актуальных релизов типовых 1С из DevOps

Черновик задачи из чата 2026-11-27: отдать по запросу HTML-страницу с текущими конфигурациями (БП / БухКОРП / УТ / ЗУП), данные — из ИБ DevOps.

**Статус:** правило в DevOps создано (2026-11-27), отдаёт сырой `text/html`.

## Документы

| Файл | Содержание |
|---|---|
| [01_ideya_i_resheniya.md](./01_ideya_i_resheniya.md) | Идея, решения из чата (почему не PHP), целевой контракт API |
| [02_istochnik_dannyh.md](./02_istochnik_dannyh.md) | Источник истины, типы пакетов, programName, как снять снимок сейчас |
| [data/snapshot_2026-11-27.md](./data/snapshot_2026-11-27.md) | Живой снимок DevOps на 27.11.2026 |
| [scripts/devops_latest_releases.bsl](./scripts/devops_latest_releases.bsl) | Рабочий BSL: актуальный binary по Accounting / AccountingCorp / Trade / HRM |
| [scripts/seed_web_releases_rule.bsl](./scripts/seed_web_releases_rule.bsl) | Seed: участник / группа / правило HTML |
| [scripts/seed_hrm_branch_participants.bsl](./scripts/seed_hrm_branch_participants.bsl) | Seed: `1C.HRM` (39+) + `1C.HRM.38` в `1C.Configurations` |
| [scripts/fragments/](./scripts/fragments/) | Фрагменты `executeCode` правила (≤1024) |
| [scripts/probe_web_releases_prereqs.bsl](./scripts/probe_web_releases_prereqs.bsl) | Предпроверка имён участников/групп/коллизий |

## Цель (коротко)

Правило-метод API в DevOps (транспорт `api`), `GET`, RelativeURL `/updates/info`, токен `releases`: BSL собирает HTML-таблицу из `Справочник.КоннекторПакеты` и отдаёт сырой `text/html`.

| | |
|---|---|
| URL | `http://office.profaliance.ru/devops/hs/connectorapi/updates/info?token=releases` |
| Правило таблицы | `web-releases api /updates/info` |
| Правило описания | `web-releases api /updates/news` (`?program=&version=&url=`) |
| Источник | группа `web-releases users` |
| Участник / токен | `web-releases user` / `releases` |
| Приёмник | `ЭтаБаза.1C.UpdatesSessionStorage` |
| UI | клик по версии (сигнатура релиза) → detail-row, `aria-busy`, прокси+кэш `web-releases.newsHtml`; зелёная ▲ у новой версии (`localStorage` `web-releases.seen`, 5 суток с первого показа) |
| AllowLog | нет (пока) |
| Откат | [snapshots/2026-12-04_pre-expand](./snapshots/2026-12-04_pre-expand/) |

Актуальный релиз = поле `Version` у последнего успешного (`Результат=200`) пакета `1C.programUpdateBinary` по каждому `programName` (без whitelist).  
ЗУП (`HRM`) — две строки: ветка `3.1.38` (`1C.HRM.38`) и ветка `3.1.39+` (`1C.HRM`). Ключ строки: `HRM#38` / `HRM#39`.  
Статика news на VPS: `/releases/news/{folder}/{version_with_underscores}.html`, где для ЗУП `folder` = `HRM.38` или `HRM.39` (остальные программы — имя `program`). При publish cleanup удаляет другие `.html` **только внутри той же папки**.  
В колонке «Конфигурация» — полное официальное имя; строки отсортированы по алфавиту.  
Платформа релиза = `configurationUpdateResponse.platformVersion` из связанного JSON `1C.programUpdateInfo` (не константа участника `8.3.23.1997`).

### Встраивание на Tilda (www.profaliance.ru)

Блок **T123 «HTML-код»** или HTML-элемент в Zero Block:

```html
<iframe
  src="http://office.profaliance.ru/devops/hs/connectorapi/updates/info?token=releases"
  title="Актуальные релизы типовых 1С"
  style="width:100%;min-height:520px;border:0;background:#fff"
  loading="lazy"></iframe>
```

Ограничения: URL сейчас **офисный** (`office.profaliance.ru`) — с публичного сайта его увидят только посетители во внутренней сети/VPN; для интернета нужен публичный reverse-proxy или статическое зеркало HTML. Плюс на DevOps/Apache не должно быть `X-Frame-Options: DENY` / жёсткого CSP `frame-ancestors` для origin Тильды.

## Как снять снимок прямо сейчас

Клиент: `~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py`.  
Для профиля `devops` Basic **снимать** (иначе блокировка `jobDataTransfer`):

```bash
cd ~/Documents/Cursor/v8_SelfStorage_Acc
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 scripts/connectorapi_1c.py --profile devops --timeout 180 \
  code-file ~/Documents/Cursor/v8_ControlCenter/web-releases/scripts/devops_latest_releases.bsl
```

Ответ — в `response.Текст`. Нужна сеть до `office.profaliance.ru`.

## Связанные материалы вне папки

- Канон релизов: `~/Documents/Cursor/knowledgebase/docs/devops-aktualnye-relizy-tipovyh-konfiguracij-1c.md`
- Endpoints: `~/Documents/Cursor/knowledgebase/docs/connectorapi-endpoints.md`
- Правило Cursor: `~/Documents/Cursor/.cursor/rules/devops-1c-relizy-obnovleniya.mdc`
- Соседняя задача по доставке релизов: `../tasks/devops-additional-release/`

## Что делать дальше в этом воркспейсе

1. При правках HTML — править [scripts/fragments/](./scripts/fragments/), пересобрать и прогнать [scripts/seed_web_releases_rule.bsl](./scripts/seed_web_releases_rule.bsl) (идемпотентный upsert).
2. По желанию: `AllowLog=File`, колонка ветки ЗУП, ARAutomation.
3. Токен `releases` — только для внутренней сети; наружу не светить.
