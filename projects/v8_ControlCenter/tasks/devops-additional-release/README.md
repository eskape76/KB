# DevOps: релизы обеих веток (ЗУП 3.1.38 для 8.3 и 3.1.39+ для 8.5)

Задача: DevOps скачивает только рекомендуемый релиз из `configurationUpdateResponse`, поэтому для клиентов на платформе 8.3.27 нет релиза ветки 3.1.38 (3.1.38.151). Нужно доработать правила `update-api.1c.ru`, чтобы скачивались оба релиза.

Статус на 2026-11-22: анализ и черновик постановки на месте. Правила коннектора **не менялись**. 22.11.2026 вручную скачан binary ЗУП **3.1.38.151** (info-пакет → `/update` → `/download BINARY`). Инструкция: [05_ruchnoe_skachivanie_konkretnogo_reliza.md](./05_ruchnoe_skachivanie_konkretnogo_reliza.md).

## Документы

| Файл | Содержание |
|---|---|
| [01_razbor_cepochki_pravil.md](./01_razbor_cepochki_pravil.md) | Разбор цепочки `/programVersion initiation → /info → /update → /download BINARY` и правил выдачи клиентам: сценарии, параметры, процедуры целиком, схема пакетов, состояние на 20.11.2026 |
| [02_additionalReleaseUpdate.md](./02_additionalReleaseUpdate.md) | Что такое `additionalReleaseUpdate`, живой ответ для ЗУП, серия проверочных запросов, история в DevOps |
| [03_dubli_i_zacikliwanie.md](./03_dubli_i_zacikliwanie.md) | Дубли бинарников (22 из 344), разбор случая Accounting 09.06.2026, места защиты и предлагаемые проверки |
| [04_postanovka_chernovik.md](./04_postanovka_chernovik.md) | Черновик постановки: цель, принципиальные вопросы, изменения по правилам, риски, план проверки, открытые вопросы |
| [05_ruchnoe_skachivanie_konkretnogo_reliza.md](./05_ruchnoe_skachivanie_konkretnogo_reliza.md) | Как вручную скачать конкретный релиз (эталон: ЗУП 3.1.38.151), расписания, postpone, побочные листы |
| [data/](./data/) | Выгрузки: просмотр всех `programUpdateInfo`, пакеты с сентября 2026, листы `programVersion`, сессии 08–09.06.2026 |
| [scripts/](./scripts/) | BSL-скрипты и `probe_update_api_info.py`, которыми собраны данные |

## Главные выводы

1. **В рекомендуемых релизах ветки 38 больше нет.** С 21.10.2026 `/info` рекомендует 3.1.39.x. Ветка 38 добрана вручную до **3.1.38.151** (22.11.2026); до этого последний binary ветки 38 был 3.1.38.123.
2. **3.1.38.151 приходит в `additionalReleaseUpdate`.** Живой запрос для 3.1.38.123 возвращает его с `upgradeSequence` `373fd896-…` и платформой 8.3.27.1688. Правило `/info` кладёт этот ответ в файл пакета, но в параметры берёт только основной релиз.
3. **Платформа в запросе и `updateType` на ответ не влияют.** Подстановка 8.3.27 или 8.5 ничего не меняет.
4. **Точка входа `/info` выбрана верно.** Разворачивать массив логично на шагах 9–11. Цель `/update` определяют `programVersionUin` + `upgradeSequence`.
5. **Дубли бинарников случаются уже сейчас.** Пример: Accounting 3.0.199.13 скачан трижды 09.06.2026. Защита есть только у неподтверждённых листов в `/programVersion initiation`.
6. **Одного разворачивания массива мало.** После скачивания 38.151 лист ветки 38 закроется (основной релиз 39.87 уже скачан), и новые релизы ветки 38 искать станет некому. Нужна отдельная логика опроса ветки (см. 04, раздел 3.1).
7. **Проверку «уже скачано» нужно делать в `/download BINARY` по `actualVersion`,** а не в `/info` по цели: `/update` выдаёт шаги `upgradeSequence`, а не всегда финальную цель.

## Как повторить запросы

Клиент лежит в соседнем проекте: `~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py`. Basic-учётные данные надо снимать (иначе блокировка учётки DevOps):

```bash
cd ~/Documents/Cursor/v8_SelfStorage_Acc
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 scripts/connectorapi_1c.py --profile devops --timeout 300 \
  code-file ~/Documents/Cursor/v8_ControlCenter/tasks/devops-additional-release/scripts/<файл>.bsl
```

Ответ в `response.Текст`. Требуется сеть (`office.profaliance.ru`).

| Скрипт | Что делает |
|---|---|
| `dump_rules_and_participants.bsl` | Правила цепочки и параметры участника целиком. **Вывод содержит логин и пароль 1С update-api. Не сохранять и не коммитить.** |
| `dump_groups_and_initiative_jobs.bsl` | Группы участников (с маскировкой логина и пароля), регламентные задания запуска инициатив |
| `scan_programUpdateInfo_files.bsl` | Читает файлы всех `programUpdateInfo` из хранилища сессий и выводит основной релиз и `additionalReleaseUpdate` |
| `list_update_packages_since_2026-09.bsl` | Пакеты info, request, binary с параметрами |
| `list_programVersion_packages.bsl` | Листы `1C.programVersion` и их подтверждение |
| `count_duplicate_requests_binaries.bsl` | Количество дублей request и binary по «программа + версия» |
| `timeline_accounting_2026-06-09.bsl` | Хронология пакетов Accounting 08–09.06.2026 |
| `sessions_windows_2026-06-08_09.bsl` | Сессии коннектора в окнах вокруг дублей |
| `sessions_update_api_by_day.bsl` | Сводка сессий `update-api` за период (подставить даты) |
| `probe_update_api_info.py` | Анонимный запрос `/info` к update-api.1c.ru с произвольной версией и платформой |
| `create_hrm_38_151_info_package.bsl` | Разовое создание info-пакета для скачивания HRM 3.1.38.151 |
| `verify_hrm_38_151_info_package.bsl` | Проверка неподтверждённого info и JSON файла |
| `probe_schedules_and_postpone.bsl` | Расписания инициатив и активные `rulePostpone` |
| `probe_hrm_39_87_wait_state.bsl` | Binary/листы 39.87 и 38.151, очередь ожидания |

Хранилище сессий DevOps: `\\icpm-fs01.profaliance.ru\Connector\v8_DevOps\1СUpdatesSessionStorage\Ok\ГГГГ\ММ\ДД\` (читается из BSL на сервере DevOps, с Mac без VPN недоступно).

## Связанные материалы вне проекта

- Канон по актуальным релизам: `~/Documents/Cursor/knowledgebase/docs/devops-aktualnye-relizy-tipovyh-konfiguracij-1c.md`
- Канон по endpoint'ам: `~/Documents/Cursor/knowledgebase/docs/connectorapi-endpoints.md`
- Правило Cursor (рабочее пространство Cursor): `.cursor/rules/devops-1c-relizy-obnovleniya.mdc`

Канон по актуальным релизам нужно будет обновить после доработки (колонка «ветка» и реальная платформа релиза). Сейчас в нём платформа показана как `8.3.23.1997` — это константа участника, а не реальная платформа релиза.

## Что делать дальше

Согласовать вопросы из раздела 8 документа [04_postanovka_chernovik.md](./04_postanovka_chernovik.md), затем оформить постановку и проверить `/update` для пары (`042b9dac-…`, `373fd896-…`) до изменения правил.
