# Helpdesk Дебет (helpdesk.debet51.ru) — API и доступ

Хелпдеск бухгалтерского аутсорсинга **Дебет**. Интеграция с контрольным центром `v8_Debet51_ControlCenter` — модуль `охдОбменСХД`, внешний источник `СкрверХДТест`.

Связано: [jira-profaliance.md](./jira-profaliance.md) (проект DBT), `v8_Debet51_ControlCenter/conf_main/CommonModules/охдОбменСХД/`.

## Доступ агента

| Что | Значение |
|-----|----------|
| URL UI | `https://helpdesk.debet51.ru` |
| URL API | `https://helpdesk.debet51.ru/api/` |
| **Логин (только этот)** | `e.karasev` |
| Пароль | `DEBET51_HELPDESK_PASSWORD` (локально на Mac, **не в git**) |
| Email | `e.karasev@profaliance.ru` |

**Не использовать** для API техническую учётку из настроек КЦ (`e.pokrovskaya` в `охдНастройкиПодключенияКВнешнимСервисамХД`) — только `e.karasev`.

```bash
export DEBET51_HELPDESK_USER=e.karasev
export DEBET51_HELPDESK_PASSWORD='…'   # задать локально

curl -sS -u "${DEBET51_HELPDESK_USER}:${DEBET51_HELPDESK_PASSWORD}" \
  "https://helpdesk.debet51.ru/api/taskstatus?pagesize=1"
# ожидается JSON-массив статусов, HTTP 200
```

## URL заявки в браузере

```
https://helpdesk.debet51.ru/Task/View/{Id}
```

Пример: заявка `110527` → `https://helpdesk.debet51.ru/Task/View/110527`.

Поле `ServiceDeskPath` в SQL ХД (`dbo.User`) — тот же шаблон.

## Проект (сервис) ИП Карасева

| Поле | Значение |
|------|----------|
| Наименование | Карасева Н. Н. ИП |
| ИНН | 614706147213 |
| `serviceid` в API | **180** |
| Справочник КЦ | `охдСервисыХД`, ИД = `180` |
| Регистр соответствия | `охдСоответствиеОрганизацииКЦСервисуХД` |

Фильтр заявок клиента: query-параметр **`serviceid=180`**.

## Проект (сервис) ЦВП Профальянс

| Поле | Значение |
|------|----------|
| Наименование | Центр Внедрения Профальянс |
| `serviceid` в API | **178** |
| Код сервиса | `Profaliance.L2` |

Фильтр заявок ЦВП: **`serviceid=178`**. Пример: заявка `113071` (выписки августа 2026).

## Авторизация API

HTTP **Basic**: `Authorization: Basic base64(login:password)`.

На стороне 1С (`охдОбменСХД.ВыполнитьHTTPМетод`) адрес собирается как `{АдресПодключенияКСервису}\api\` + ресурс.

## Основные ресурсы API (GET)

Базовый префикс: `https://helpdesk.debet51.ru/api/`

| Ресурс | Назначение |
|--------|------------|
| `settings` | настройки инстанса |
| `service` | список сервисов (проектов клиентов) |
| `taskstatus` | статусы заявок |
| `taskpriority` | приоритеты |
| `user` | пользователи |
| `task` | список заявок |
| `task/{id}` | одна заявка |

Методы создания/изменения в КЦ: `POST`/`PUT` на `task`, `newtask` и др. — см. `охдОбменСХД`.

## Типовые query-параметры (`task`)

| Параметр | Пример | Описание |
|----------|--------|----------|
| `serviceid` | `180` | заявки сервиса (клиента) |
| `pagesize` | `100` | размер страницы |
| `page` | `1` | номер страницы (есть `Paginator.PageCount`) |
| `sort` | `Changed asc` | сортировка |
| `include` | `STATUS,PRIORITY,SERVICE,USER` | связанные справочники в ответе (можно перечислять через запятую в одном параметре) |

Ответ списка: `{ "Tasks": [...], "Statuses": [...], "Priorities": [...], "Paginator": { "PageCount": N, ... } }`.

## Незакрытые заявки

В API статус **«Закрыта»** имеет `IsFinal: true` (единственный финальный). Все остальные статусы — незакрытые, в том числе «Выполнена», «Открыта», «В процессе».

Проверка в Python:

```python
statuses = {s["Id"]: s for s in get("/taskstatus?pagesize=200")}
final_ids = {sid for sid, s in statuses.items() if s.get("IsFinal")}
open_tasks = [t for t in tasks if t["StatusId"] not in final_ids]
```

## Примеры curl

Список незакрытых заявок ИП Карасева (первая страница):

```bash
curl -sS -u "${DEBET51_HELPDESK_USER}:${DEBET51_HELPDESK_PASSWORD}" \
  "https://helpdesk.debet51.ru/api/task?serviceid=180&pagesize=100&include=STATUS,PRIORITY&sort=Changed%20desc&page=1"
```

Одна заявка:

```bash
curl -sS -u "${DEBET51_HELPDESK_USER}:${DEBET51_HELPDESK_PASSWORD}" \
  "https://helpdesk.debet51.ru/api/task/110527?include=STATUS,PRIORITY,USER"
```

## Комментарий и закрытие заявки (PUT)

1. `GET /task/{id}` — взять актуальное поле **`Changed`** (оптимистическая блокировка).
2. `PUT /task/{id}` с телом JSON:

```json
{
  "Id": 70622,
  "StatusId": 28,
  "Comment": "Закрываю заявку как неактуальную.",
  "IsPrivateComment": false,
  "Changed": "2022-11-09T09:00:04.937"
}
```

| Поле | Значение |
|------|----------|
| `StatusId` | **28** — статус «Закрыта» (`IsFinal: true`) |
| `Comment` | текст комментария (попадает в `tasklifetime`) |
| `IsPrivateComment` | `false` — публичный комментарий |
| `Changed` | из ответа `GET` (обязательно, иначе возможен отказ) |

Пример curl:

```bash
CHANGED=$(curl -sS -u "${DEBET51_HELPDESK_USER}:${DEBET51_HELPDESK_PASSWORD}" \
  "https://helpdesk.debet51.ru/api/task/70622" \
  | python3 -c "import json,sys; print(json.load(sys.stdin)['Task']['Changed'])")

curl -sS -u "${DEBET51_HELPDESK_USER}:${DEBET51_HELPDESK_PASSWORD}" \
  -X PUT "https://helpdesk.debet51.ru/api/task/70622" \
  -H 'Content-Type: application/json; charset=utf-8' \
  -d "{\"Id\":70622,\"StatusId\":28,\"Comment\":\"Закрываю заявку как неактуальную.\",\"IsPrivateComment\":false,\"Changed\":\"${CHANGED}\"}"
```

Проверка: `GET /task/{id}` → `StatusName` = «Закрыта», `Closed` заполнена. История: `GET /tasklifetime?taskid={id}`.

Сервисы с «Карасев» в имени:

```bash
curl -sS -u "${DEBET51_HELPDESK_USER}:${DEBET51_HELPDESK_PASSWORD}" \
  "https://helpdesk.debet51.ru/api/service?pagesize=500" \
  | python3 -c "import json,sys; d=json.load(sys.stdin); [print(s['Id'], s['Name']) for s in d.get('Services',[]) if 'арас' in s.get('Name','').lower()]"
```

## Запросы через connectorapi (КЦ на VM)

Получить `serviceid` и настройки подключения (без пароля e.karasev):

```bash
export CONNECTOR_BASE='http://10.211.55.4/v8_Debet51_ControlCenter/hs/connectorapi/execquery'
export CONNECTOR_TOKEN=cursor
cd ~/Documents/Cursor/v8_SelfStorage_Acc
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 scripts/connectorapi_1c.py query \
  'выбрать Соответствие.Сервис.ИД, Соответствие.Организация.Наименование из РегистрСведений.охдСоответствиеОрганизацииКЦСервисуХД как Соответствие где Соответствие.Организация.Наименование подобно "%Карасев%"'
```

Прямой запрос к SQL ХД через внешний источник на VM **часто недоступен** (ошибка аутентификации ОС к SQL Server). Для анализа использовать **REST API** с `e.karasev`.

Документ `ЗаявкаХД` в локальной VM — срез 2017 года; актуальные данные только в production HD.

## Поведение агента

- API хелпдеска Дебет — **только** `e.karasev` + `DEBET51_HELPDESK_PASSWORD`.
- Пароль **не коммитить** и не дублировать в чате без необходимости.
- Не путать с Jira HH (`HH_JIRA_TOKEN`) и Jira Профальянс (`PROFALIANCE_JIRA_PASSWORD`).
- Для ссылок пользователю давать полный URL `https://helpdesk.debet51.ru/Task/View/{Id}`.

Проверено: 2026-06-22, API `task` / `taskstatus` / `service`, сервис 180, вход `e.karasev`.
