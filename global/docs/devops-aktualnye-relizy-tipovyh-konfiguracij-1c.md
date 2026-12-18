# Актуальные релизы типовых конфигураций 1С из базы DevOps

Источник истины по скачанным пакетам обновлений: ИБ **DevOps** (`http://office.profaliance.ru/devops/`), справочник `КоннекторПакеты`, типы:

| Тип пакета | Смысл |
|---|---|
| `1C.programUpdateInfo` | ответ `/update` (версия в запросе / текущая точка проверки) |
| `1C.programUpdateRequest` | запрос скачивания дистрибутива |
| `1C.programUpdateBinary` | **скачанный ZIP целевого релиза** — это и есть актуальная версия пакета |

**Актуальный релиз** для ответа пользователю = поле `Version` у последнего успешного (`Результат=200`) пакета `1C.programUpdateBinary` по ключу строки (см. ЗУП ниже).

Участники Коннектора (имена программ):

| programName | Участник DevOps | Конфигурация (официальное имя) |
|---|---|---|
| `Accounting` | `1C.Accounting` | Бухгалтерия предприятия |
| `AccountingCorp` | `1C.AccountingCorp` | Бухгалтерия предприятия КОРП |
| `Trade` | `1C.Trade` | Управление торговлей |
| `HRM` | `1C.HRM` (`BranchLine=3.1.39`) | Зарплата и управление персоналом **3.1.39+** |
| `HRM` | `1C.HRM.38` (`BranchLine=3.1.38`) | Зарплата и управление персоналом **3.1.38** |
| `ARAutomation` | `1C.ARAutomation` | Комплексная автоматизация (по запросу) |

### ЗУП: две параллельные ветки

С осени 2026 у ЗУП две линии релизов (платформа 8.3 ↔ 8.5 и далее):

| Ключ в отчёте | Ветка версий | Участник | Смысл |
|---|---|---|---|
| `HRM#38` | `3.1.38.*` | `1C.HRM.38` | линия 8.3 / «старая» редакция |
| `HRM#39` | `3.1.39.*` и выше (`3.1.40…`) | `1C.HRM` | актуальная рекомендуемая линия |

В web-releases и в `devops_latest_releases.bsl` для `HRM` берётся **последний binary на каждую ветку** (не один «самый свежий по дате»).  
Seed участников: `v8_ControlCenter/web-releases/scripts/seed_hrm_branch_participants.bsl`.

**Ограничение:** пока в `/info` нет guard по `BranchLine`, лист `1C.HRM.38` после опроса может подтвердиться в сторону 39+ без добора новых `3.1.38.x`. Отчёт обе ветки уже показывает; непрерывный добор 38.x — отдельная доработка postpone.

HTML-страница: `http://office.profaliance.ru/devops/hs/connectorapi/updates/info?token=releases`  
(внутренняя сеть; канон задачи — `v8_ControlCenter/web-releases/`).

Хранилище файлов (исторически): `\\icpm-fs01.profaliance.ru\Connector\v8_DevOps\1СUpdatesSessionStorage\` (с Mac без VPN/монтирования недоступно; для версий достаточно справочника пакетов).

Канон endpoints: [connectorapi-endpoints.md](./connectorapi-endpoints.md) (профиль `devops`).

---

## Как спросить агента

Формулировки вроде «есть обновления 1С?», «актуальные релизы БП/УТ/ЗУП», «что нового в типовых» → агент:

1. читает этот документ;
2. **заново** дергает DevOps (не опирается только на снимок ниже);
3. выводит таблицу с **полными официальными именами**, для ЗУП — **две строки** (3.1.38 и 3.1.39+), по возможности **по алфавиту** имён конфигураций.

---

## Запрос (connectorapi)

Клиент: `~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py`.

**Важно:** для профиля `devops` HTTP Basic **не нужен**. Если в shell задан `OFFICE_EKARASEV_PASSWORD`, скрипт подставляет Basic `jobDataTransfer` → на DevOps возможна **блокировка** учётки («Превышено допустимое количество ошибок…»). Всегда снимать Basic:

```bash
cd ~/Documents/Cursor/v8_SelfStorage_Acc
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 scripts/connectorapi_1c.py --profile devops --timeout 180 \
  code-file ~/Documents/Cursor/v8_ControlCenter/web-releases/scripts/devops_latest_releases.bsl
```

Скрипт (актуальный, с ветками ЗУП): [devops_latest_releases.bsl](file:///Users/eskape/Documents/Cursor/v8_ControlCenter/web-releases/scripts/devops_latest_releases.bsl)  
Копия для привычного пути: [v8_SelfStorage_Acc/scripts/devops_latest_releases.bsl](file:///Users/eskape/Documents/Cursor/v8_SelfStorage_Acc/scripts/devops_latest_releases.bsl)  
Ответ в `response.Текст` (строки `key | program | binary_version | …`).

Команда — именно **`code-file`**, не `code` (иначе путь к файлу уйдёт в 1С как текст BSL).

Проверка связи:

```bash
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 scripts/connectorapi_1c.py --profile devops query 'выбрать первые 1
|
|	1 Поле'
```

---

## Логика отбора в BSL (кратко)

1. Выбрать из `Справочник.КоннекторПакеты` пакеты типов `1C.programUpdateInfo` / `1C.programUpdateBinary`, без пометки удаления, `упорядочить по Получен убыв`.
2. Из ТЧ `Параметры` взять `programName`, `Version` / `versionNumber`, `platformVersion`, `FromVersions`.
3. Ключ строки = `programName`; для `HRM` — `HRM#38` или `HRM#39` по третьему сегменту версии (`38` vs всё остальное ≥39).
4. Для каждого ключа оставить **первый** (самый свежий) binary и info.
5. В таблицу пользователю — колонка binary (`Version` + дата `Получен`), имена — полные официальные.

Запросы 1С — стиль 1.7 (строчные ключевые слова, `|`, ведущая запятая), как в скрипте.

Доп. дампы разбора (история 2026-10):  
[dump_devops_latest_acc_hrm.bsl](file:///Users/eskape/Documents/Cursor/v8_SelfStorage_Acc/scripts/logs/dump_devops_latest_acc_hrm.bsl),  
[dump_devops_latest_trade.bsl](file:///Users/eskape/Documents/Cursor/v8_SelfStorage_Acc/scripts/logs/dump_devops_latest_trade.bsl),  
[dump_devops_update_packages.bsl](file:///Users/eskape/Documents/Cursor/v8_SelfStorage_Acc/scripts/logs/dump_devops_update_packages.bsl).

---

## Формат ответа пользователю

Всегда таблица (после живого запроса), по алфавиту официальных имён:

| Конфигурация | Ключ / programName | Актуальный релиз | Дата пакета (Получен) | Платформа |
|---|---|---|---|---|
| Бухгалтерия предприятия | Accounting | … | … | … |
| Бухгалтерия предприятия КОРП | AccountingCorp | … | … | … |
| Зарплата и управление персоналом 3.1.38 | HRM#38 | … | … | … |
| Зарплата и управление персоналом 3.1.39+ | HRM#39 | … | … | … |
| Комплексная автоматизация | ARAutomation | … | … | … |
| Управление торговлей | Trade | … | … | … |

При необходимости — кратко цепочку `FromVersions` у последнего binary.

---

## Снимок на 2026-12-10 (проверка connectorapi + web-releases)

| Конфигурация | Ключ | Актуальный релиз (binary) | Дата пакета |
|---|---|---|---|
| Бухгалтерия предприятия | Accounting | **3.0.213.17** | 04.12.2026 15:42 |
| Бухгалтерия предприятия КОРП | AccountingCorp | **3.0.213.17** | 04.12.2026 15:43 |
| Зарплата и управление персоналом 3.1.38 | HRM#38 | **3.1.38.151** | 22.11.2026 19:31 |
| Зарплата и управление персоналом 3.1.39+ | HRM#39 | **3.1.40.24** | 10.12.2026 09:43 |
| Комплексная автоматизация | ARAutomation | **2.5.27.122** | 09.12.2026 20:43 |
| Управление торговлей | Trade | **11.5.27.122** | 09.12.2026 20:45 |

Исторический снимок 2026-10-13 (до разделения веток ЗУП): ЗУП binary был **3.1.38.123**; БП/КОРП **3.0.208.14**; УТ **11.5.27.98**.

---

## Замечания

- `versionNumber` в `programUpdateInfo` часто = версия **точки проверки**, не целевой релиз; целевой — `Version` binary.
- `platformVersion` в параметрах пакета часто = константа участника (`8.3.23.1997`); для UI web-releases платформа релиза читается из JSON info (`configurationUpdateResponse.platformVersion`).
- Не путать с версией конфигурации конкретной рабочей ИБ — это каталог обновлений DevOps.
