# Jira HH: публикация времени (worklog) по заявке

Связано с репозиторием **ЗУПХХ**: `scripts/jira/publish_grouped_worklogs_to_jira.py`, правило `.cursor/rules/HH-jira.mdc`.

## Доступ

| Что | Значение |
|-----|----------|
| URL | `https://jira.hh.ru` (или `JIRA_BASE`) |
| Токен | `HH_JIRA_TOKEN` → заголовок `Authorization: Bearer …` |
| VPN | **Cisco AnyConnect** к сети HH обязателен для REST из Mac |

Без VPN: пустой ответ, HTML вместо JSON — это не «битый токен», а нет маршрута.

## Поведение агента (обязательно)

**Без явного запроса пользователя комментарий к worklog не придумывать и не подставлять.**

- Перед POST спросить текст комментария **или** использовать формулировку, которую пользователь дал в том же сообщении (дословно / по согласованию).
- Не генерировать «описательные» комментарии вроде перечня сделанного по контексту чата, если пользователь просил только «отметить N часов» / «отметить N минут» без текста.
- В комментарий worklog **не переносить** из чата: что именно делалось, диагностику, имена модулей и процедур, шаги публикации — **если пользователь отдельно не попросил** текст для Jira.
- Запрос вида «отметь 45 минут по задаче OCS-…» без фразы для комментария: только время (и при необходимости дата `started`), комментарий пустой или минимальный по договорённости команды, не описание работы.
- Исключение: пользователь явно указал комментарий (например `05.` или конкретную фразу).

## API: одна запись

**Обязательно:** query-параметр `adjustEstimate=auto` — Jira уменьшает поле «Осталось» на время записи. Без этого (`adjustEstimate=leave`) растёт только «Затрачено», оценка не меняется (типичная ошибка при POST из скриптов/агента).

```http
POST /rest/api/2/issue/{ISSUE_KEY}/worklog?adjustEstimate=auto
Content-Type: application/json
Authorization: Bearer {HH_JIRA_TOKEN}
```

Тело (пример):

```json
{
  "comment": "текст от пользователя",
  "started": "2026-05-21T02:00:00.000+0300",
  "timeSpentSeconds": 18000
}
```

| Поле | Смысл |
|------|--------|
| `timeSpentSeconds` | секунды (`5h` → `18000`) |
| `started` | начало работы, **Europe/Moscow**, формат `YYYY-MM-DDTHH:MM:SS.000+0300` |
| `comment` | только с согласия пользователя |
| `adjustEstimate=auto` | **всегда** при публикации worklog через API (агент, curl, скрипты), если пользователь явно не попросил оставить оценку |

`adjustEstimate=leave` — только по явной просьбе (например дублировать учёт без изменения оценки).

Успех: HTTP **201**, в ответе `id`, `self`, `timeSpent`.

### Если «Осталось» уже не уменьшилось (worklog с `leave`)

Проверка: `remainingEstimateSeconds >= originalEstimateSeconds` при `timeSpentSeconds > 0`.

Исправление без удаления worklog — PUT оценки:

```http
PUT /rest/api/2/issue/{ISSUE_KEY}
Content-Type: application/json
```

```json
{
  "fields": {
    "timetracking": {
      "remainingEstimate": "0h"
    }
  }
}
```

Значение: `max(0, originalEstimateSeconds - timeSpentSeconds)` в формате Jira (`2h 30m`, `0m`).

### curl (Mac)

```bash
curl -sS -X POST \
  -H "Authorization: Bearer $HH_JIRA_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  "https://jira.hh.ru/rest/api/2/issue/OCS-16743/worklog?adjustEstimate=auto" \
  -d '{"comment":"…","started":"2026-05-21T02:00:00.000+0300","timeSpentSeconds":18000}'
```

Проверка существующих записей:

```bash
curl -sS -H "Authorization: Bearer $HH_JIRA_TOKEN" \
  "https://jira.hh.ru/rest/api/2/issue/OCS-16743/worklog?maxResults=20"
```

## Пакетная публикация (УФФ / счёт)

Скрипт в **ЗУПХХ**:

```bash
# только план (dry-run)
python3 scripts/jira/publish_grouped_worklogs_to_jira.py

# отправка
HH_JIRA_TOKEN=… python3 scripts/jira/publish_grouped_worklogs_to_jira.py --publish
```

Вход: `scripts/jira/supplemental_worklog_for_invoice_grouped.tsv` (дата МСК, заявка, часы).

Правила времени в скрипте (не менять без договорённости):

- комментарий в скрипте зафиксирован как **`05.`** — для счёта; для разовых записей пользователь задаёт текст отдельно;
- **первая** заявка в календарный день: `started` = этот день **02:00** МСК;
- следующие заявки в тот же день: `started` = предыдущий `started` + `timeSpentSeconds` предыдущей.

Результат публикации: `scripts/jira/supplemental_worklog_published.manifest.json`.

## Частые ошибки

| Симптом | Причина |
|---------|---------|
| Таймаут / пусто | VPN выключен |
| 401 / 403 | токен или права на worklog |
| 404 | неверный ключ заявки |
| Дубль по смыслу | повторный POST без проверки worklog за день |
| «Затрачено» выросло, «Осталось» нет | POST с `adjustEstimate=leave` вместо `auto` |

## Ссылки

- ЗУПХХ: `.cursor/rules/HH-jira.mdc` — токен, VPN, кэши при недоступности API
