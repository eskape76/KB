# Jira Профальянс

Внутренняя Jira компании **Профальянс** (проекты внедрения 1С, в т.ч. **DBT** — Debet51 Control Center).

Связано с office-базами: [connectorapi-endpoints.md](./connectorapi-endpoints.md) (`office.profaliance.ru`).

## Доступ

| Что | Значение |
|-----|----------|
| URL (рабочий) | `http://jira4.profaliance.ru:8080` |
| URL без порта | `http://jira4.profaliance.ru` — **не отвечает** (таймаут на :80) |
| Старый хост | `http://jira.profaliance.ru:8080` — **недоступен** (таймаут; в коде остались старые ссылки) |
| Логин | `e.karasev` |
| Пароль | `PROFALIANCE_JIRA_PASSWORD` (локально на Mac, **не в git**) |
| VPN | для проверки с Mac **не требовался** (2026-06) |

Пример ссылки на задачу: `http://jira4.profaliance.ru:8080/browse/DBT-102`.

В комментариях BSL в конфигурациях Профальянс — тот же формат URL с `:8080`.

## Проверка (curl)

```bash
export PROFALIANCE_JIRA_USER=e.karasev
export PROFALIANCE_JIRA_PASSWORD='…'   # задать локально

curl -sS -u "${PROFALIANCE_JIRA_USER}:${PROFALIANCE_JIRA_PASSWORD}" \
  -o /dev/null -w "%{http_code}\n" \
  "http://jira4.profaliance.ru:8080/secure/Dashboard.jspa"
# ожидается 200, title «System Dashboard - Profaliance»

curl -sS -u "${PROFALIANCE_JIRA_USER}:${PROFALIANCE_JIRA_PASSWORD}" \
  "http://jira4.profaliance.ru:8080/browse/DBT-102" | grep -o '<title>[^<]*'
```

## REST API

Стандартные пути **`/rest/api/2/…`** и **`/rest/api/latest/…`** отдают **404** (старый инстанс, Tomcat 6). Для автоматизации из скриптов ориентироваться на **веб-интерфейс** или уточнять у админов Jira, включён ли REST.

Для сравнения: Jira HH — [jira-worklog-publikaciya.md](./jira-worklog-publikaciya.md) (`HH_JIRA_TOKEN`, VPN AnyConnect).

## LDAP / домен

Реквизиты LDAP (сервер, base DN, bind) в базе знаний **не зафиксированы**. Jira принимает логин `e.karasev` (проверено входом в UI).

## Проекты (из кода)

| Ключ | Контекст |
|------|----------|
| `DBT` | Debet51 Control Center (`v8_Debet51_ControlCenter`) |

## Поведение агента

- Пароль Jira Профальянс **не коммитить** и не дублировать в чате без необходимости.
- Не путать с **Jira HH** (`jira.hh.ru`, `HH_JIRA_TOKEN`, VPN).
- В EXTCODE и комментариях к коду — полный URL с портом `:8080`.

Проверено: 2026-06-22, вход `e.karasev`, дашборд и `DBT-102` — HTTP 200.
