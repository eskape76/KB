# OCS-17171 — результат QA (grades/bands global)

**Jira:** https://jira.hh.ru/browse/OCS-17171  
**Дата:** 05.11.2026 (Europe/Moscow)  
**Вход:** [20261105_015547_OCS-17171_CODEREVIEW-FORWARD-QA-grades-bands-global.md](./20261105_015547_OCS-17171_CODEREVIEW-FORWARD-QA-grades-bands-global.md)  
**Резолюция CR:** передаю QA  
**База:** `hhhrm_31_karasev` / профиль `hhhrm_vm`  
**Скрипт приёмки:** [connectorapi_qa_grades_bands_global_acceptance.bsl](./connectorapi_qa_grades_bands_global_acceptance.bsl)  
**Лог:** [connectorapi_qa_grades_bands_global_acceptance.out](./connectorapi_qa_grades_bands_global_acceptance.out)

**Переименуй чат в `OCS-17171 qa`.**

---

## Резолюция: требуется доработка

Blocker: Process CREATE `grade` на VM падает записью `ххГрейды` из-за `ПередЗаписью` + обязательных реквизитов. Band CREATE/UPDATE ок. Serialize / Params / регресс FA ок. АП4 data-align ХХ→Дубай не прогонялся (ручной пайплайн).

---

## Покрытие критериев приёмки

| КП | Результат | Комментарий |
|----|-----------|-------------|
| АП1 serialize grade/band контракт | ок | grade=233, band=14; поля `id_1c`/`edp_id`/`code`/`name`/`is_delete`/`event_type`; без `start_date` |
| АП2 Process CREATE/UPDATE без локального edp_id | не ок (grade) / ок (band) | band CREATE+UPDATE `is_delete` 200, дубль=1; grade CREATE 500 «Не удалось записать: Грейды» |
| АП3 регресс FA/PG/positions | ок | serialize FA=7 PG=40 positions=1967; FA Process CREATE 200 |
| АП4 data-align ХХ→Дубай | не прогнан | скрипты UNION ст.1/3 статически ок; живой прогон Запросником не выполнялся |
| АП5 Params `ПометкаУдаления`/`Наименование` + рекурсия | ок (макет) / спорно (грейд runtime) | Params зеркало FA; у `ххГрейды` `ПередЗаписью` всегда перезаписывает `Наименование` = FA\PG\Level |
| АП6 scope / Params `code` пуст | ок | selfcheck+acceptance; CR: нет Process_Entity/кэш/РС/ххJSON |

---

## Прогон connectorapi

```bash
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
  --profile hhhrm_vm code-file OCS-17171/connectorapi_grades_bands_global_selfcheck.bsl

env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
  --profile hhhrm_vm --timeout 120 \
  code-file OCS-17171/connectorapi_qa_grades_bands_global_acceptance.bsl
```

Selfcheck: `успех=true`. Acceptance: `успех=false`, ошибки `ап2_grade_create; ап2_grade_update`.

### Диагностика записи `ххГрейды`

| Проба | Результат |
|-------|-----------|
| Direct `СоздатьЭлемент` + только Наименование | fail |
| Process CREATE (с/без `code` в JSON) | fail 500 |
| `ДополнительныеСвойства.ЗаписьИзАктуализации=Истина` | ok |
| `ОбменДанными.Загрузка=Истина` | ok |
| FA+PG+Level + `ДатаНачала` в будущем | ok (имя перезаписано модулем объекта) |
| Process UPDATE existing, атрибуты те же | 200 «NOT updated because it's the same» (Записать не вызывается) |

Корневая причина: `Catalogs/ххГрейды/Ext/ObjectModule.bsl` `ПередЗаписью` — запрет правки если `ТекущаяДата > ДатаНачала` (пустая дата = всегда отказ для CREATE); обязательные МД: `ДатаНачала`, `НаправлениеДеятельности`, `ГруппаДолжностей`, `УровеньДолжности`; в конце процедуры имя всегда = FA\PG\Level. ТЗ/ADR запрещают расширение контракта этими полями и не предусматривают bypass бизнес-логики при записи из Process.

---

## Негативные кейсы

1. `territory` остаётся local — IGNORED as External, объект не создан. ок.
2. `grade` с пустым `name` — Process без необработанного исключения (`code=200`); поведение спорное (не блокер отдельно от CREATE).
3. Повторный UPDATE `band` тем же `edp_id` — один объект в РС (`дубль=1`). ок.
4. Meaningful UPDATE существующего грейда с `ДатаНачала` в прошлом (типичный мастер) при реальной записи без `ЗаписьИзАктуализации` — по коду модуля ожидается отказ (не гоняли мутацию боевых строк после CREATE-блокера).

---

## Чеклисты

- общий QA: **12/15** (безопасность/роли N/A; handoff создаётся)
- эталон connector QA smoke: **3/5** применимых (happy-path serialize+Process band/FA; token / неактивное правило / Duration HTTP вне scope)

---

## Дефекты

1. **[blocker]** Process CREATE `grade` без локального соответствия падает записью  
   шаги: Process_edp_outgoing_reference body.grade[] с новым `edp_id`, `name`, без `id_1c`  
   ожидание: элемент `ххГрейды` создан, `edp_id` в РС, нет IGNORED as External  
   факт: `code=500`, «Не удалось записать: Грейды»; `_EDP_ID_1C_link` пуст

2. **[major]** Params `name` / `is_delete` для grade недостижимы при живой записи без bypass `ПередЗаписью`  
   шаги: любой CREATE/UPDATE, который доходит до `Записать`  
   ожидание: наименование и пометка из Params  
   факт: модуль объекта перезаписывает наименование; дата/уникальность реквизитов блокируют запись

3. **[minor]** АП4 data-align не закрыт прогоном  
   шаги: ст.1 ХХ → gen → ст.2–3 Дубай → remap → повтор ст.3  
   ожидание: нет «к ремапу» по ххГрейды/ххБэнды  
   факт: не выполнялось (вне VM acceptance; UNION в скриптах есть)

---

## Возврат

- аналитику: ожидался ли на периферии именно CREATE грейдов из Kafka, или только UPDATE уже существующих + data-align `edp_id`? Контракт без дат/FA/PG/Level vs обязательные реквизиты справочника.
- архитектору: нужен ADR — bypass (`ЗаписьИзАктуализации` / отключение бизнес-логики / `ОбменДанными.Загрузка` в контуре Process) и/или расширение Params/контракта; иначе АП2 grade невыполним в рамках текущего ADR-001.
- разработчику: код global/Params/UNION соответствует ТЗ; ждать ADR. Не чинить наугад `ПередЗаписью` без решения архитектора.

---

## Решение владельца (после QA, 05.11.2026)

Владелец: метод при десериализации → `ОбменДанными.Загрузка = Истина`; пока только **dev / preprod**; **завтра** — заявление расширения контракта `ххГрейды`. Актуальный handoff тимлиду:

[20261105_021554_OCS-17171_QA-FORWARD-TEAMLEAD-grades-bands-global-owner-decision.md](./20261105_021554_OCS-17171_QA-FORWARD-TEAMLEAD-grades-bands-global-owner-decision.md)
