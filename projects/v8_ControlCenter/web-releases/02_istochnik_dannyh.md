# Источник данных: пакеты обновлений в DevOps

ИБ: **DevOps** — `http://office.profaliance.ru/devops/`  
HTTP-сервис: `/hs/connectorapi/execquery` (профиль `devops` в `connectorapi_1c.py`).  
Basic для DevOps **не использовать** — достаточно токена профиля. Если в shell есть `OFFICE_EKARASEV_PASSWORD`, снимать:

```bash
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 scripts/connectorapi_1c.py --profile devops ...
```

## Типы пакетов (`Справочник.КоннекторПакеты`)

| Тип пакета | Смысл |
|---|---|
| `1C.programUpdateInfo` | ответ `/update` (версия в запросе / точка проверки) |
| `1C.programUpdateRequest` | запрос скачивания дистрибутива |
| `1C.programUpdateBinary` | **скачанный ZIP целевого релиза** — актуальная версия пакета |

**Актуальный релиз для страницы** = `Version` у последнего успешного (`Результат=200`) `1C.programUpdateBinary` по ключу строки (для ЗУП — по ветке).

`versionNumber` в `programUpdateInfo` часто = версия **точки проверки**, не целевой релиз. На страницу / в колонку «релиз» его не ставить как истину.

## programName / ключи строк

| Ключ | programName | Участник | Конфигурация (официальное имя в UI) |
|---|---|---|---|
| `Accounting` | Accounting | `1C.Accounting` | Бухгалтерия предприятия |
| `AccountingCorp` | AccountingCorp | `1C.AccountingCorp` | Бухгалтерия предприятия КОРП |
| `HRM#38` | HRM | `1C.HRM.38` | Зарплата и управление персоналом 3.1.38 |
| `HRM#39` | HRM | `1C.HRM` | Зарплата и управление персоналом 3.1.39+ |
| `Trade` | Trade | `1C.Trade` | Управление торговлей |
| `ARAutomation` | ARAutomation | `1C.ARAutomation` | Комплексная автоматизация |

Параметры пакета берутся из ТЧ `Параметры`: `programName`, `Version` / `versionNumber`, `platformVersion`, `FromVersions`.

## Логика отбора (как в скрипте)

1. Выбрать пакеты типов Info / Binary, без пометки удаления, `упорядочить по Получен убыв`.
2. Из ТЧ параметров взять programName, Version, platformVersion, FromVersions.
3. Ключ = `programName`; для `HRM` — `HRM#38` / `HRM#39` по третьему сегменту версии.
4. Для **каждого ключа** оставить первый (самый свежий) binary с `Результат=200`.
5. Платформу брать из JSON info: `configurationUpdateResponse.platformVersion`, где `configurationVersion` = `Version` binary.
6. Строки таблицы — по алфавиту официальных имён.

Рабочий скрипт: [scripts/devops_latest_releases.bsl](./scripts/devops_latest_releases.bsl).  
Команда запуска — именно **`code-file`**, не `code` (иначе путь уйдёт в 1С как текст BSL).

## Хранилище файлов

Исторически: `\\icpm-fs01.profaliance.ru\Connector\v8_DevOps\1СUpdatesSessionStorage\`  
С Mac без VPN/монтирования недоступно; для версий на странице достаточно справочника пакетов.

## Канон

Полный канон (в т.ч. снимок на 2026-10-13):  
`~/Documents/Cursor/knowledgebase/docs/devops-aktualnye-relizy-tipovyh-konfiguracij-1c.md`

Актуальный снимок этой задачи: [data/snapshot_2026-11-27.md](./data/snapshot_2026-11-27.md).
