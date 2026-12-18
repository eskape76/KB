# OCS-16900 — DEVELOPER-SUMMARY (territory → _ИзвлечьСсылки)

**Jira:** https://jira.hh.ru/browse/OCS-16900  
**Дата:** 04.08.2026 (Europe/Moscow)  
**Эталон:** `hrm_dev`  
**Статус:** сделано; залито на `hhhrm_vm`; тест 46/46 ok → code review

**Форвард CR:** `OCS-16900/20260804_025031_OCS-16900_DEVELOPER-FORWARD-CODEREVIEW-territory-izvlech-ssylki.md`

---

## Поиск вызовов `_ИзвлечьТерритории` (до правки)

| Место | Результат |
|-------|-----------|
| `hrm_dev` модули / макеты / обработки | только определение в `ххИнтеграцияEDP` + Expression Model `territory` |
| Вызовы вне Model reference | **нет** — стоп тимлиду не нужен |

После правки: живых вызовов нет; в модуле остался только блок EXTCODE `// было:`.

---

## Изменения

| Файл | Суть |
|------|------|
| `CommonTemplates/ххModel_edp_incoming_reference/Ext/Template.xml` | Expression `territory` → `_ИзвлечьСсылки(Объект, "Справочник.ТерриторииВыполненияРабот", Кэш)` |
| `CommonModules/ххИнтеграцияEDP/Ext/Module.bsl` | `_ИзвлечьТерритории` закомментирована (EXTCODE было/стало, без удаления текста) |

Поля `code` / `name` / `regional_coefficient` не менялись.

---

## Самопроверка connectorapi (`hhhrm_vm`)

1. Partial load module + Model — ok  
2. `connectorapi_territory_izvlech_ssylki.bsl` → лог `connectorapi_territory_izvlech_ssylki.out`

| Метрика | Значение |
|---------|----------|
| элементов | 46 |
| ok | 46 |
| ошибок | 0 |
| успех | true |
