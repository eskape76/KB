# OCS-17217: QA-RESULT — nationalnost-helper (wave 5)

**Jira:** https://jira.hh.ru/browse/OCS-17217
**ИБ:** `hhrm_uz_ekarasev` (10.211.55.4, ubuntu:1541)
**Дата:** 12.12.2026 17:03–17:11 MSK
**Роль:** QA Экипажа 1С
**Вход:** [ADMIN-FORWARD-QA-nationalnost-helper.md](20261212_160241_OCS-17217_ADMIN-FORWARD-QA-nationalnost-helper.md)
**Вход CR:** [CODEREVIEW-FORWARD-ADMIN-nationalnost-helper.md](20261212_160500_OCS-17217_CODEREVIEW-FORWARD-ADMIN-nationalnost-helper.md)

---

## Резолюция: **ГОТОВО К ПРИЁМКЕ**

AC-N1..AC-N3 — все выполнены. Ни одного блокирующего дефекта.

---

## Покрытие критериев приёмки

| AC | Описание | Статус |
|----|----------|--------|
| AC-N1 | `_ПреобразоватьНациональность(заполненная ссылка)` → строка `Имя_UUID` | **PASS** |
| AC-N2 | `_ПреобразоватьНациональность(пустая ссылка)` → `Неопределено` | **PASS** |
| AC-N3 | Deserialize строки → ссылка; `_setIfNotNull` null→noop; non-null→applies | **PASS** |

---

## Детали прогона

### AC-N1 — serialize заполненной ссылки

Скрипт: [qa_acn1_n2_nacionalnost_serialize.bsl](qa_acn1_n2_националnost_serialize.bsl)
Данные: `Узбек` (УИД `29125850-f62d-11f1-9673-001c424f9cc5`)

| Вход | Ожидание | Факт | Итог |
|------|----------|------|------|
| `Справочники.Национальность` → «Узбек» | `Узбек_29125850-f62d-11f1-9673-001c424f9cc5` | `Узбек_29125850-f62d-11f1-9673-001c424f9cc5` | **PASS** |

Формат `СокрЛП(Строка(ссылка)) + "_" + УИД` соответствует ТЗ. Строка совпала точно.

---

### AC-N2 — serialize пустой ссылки → Неопределено

| Вход | Ожидание | Факт | Итог |
|------|----------|------|------|
| `Справочники.Национальность.ПустаяСсылка()` | `Неопределено` | `Неопределено` | **PASS** |

---

### AC-N3 — deserialize roundtrip + `_setIfNotNull`

Скрипт: [qa_acn3_националnost_deser_setifnotnull.bsl](qa_acn3_nacionalnost_deser_setifnotnull.bsl)

| Подтест | Вход | Ожидание | Факт | Итог |
|---------|------|----------|------|------|
| N3-A deserialize→ref | `Узбек_29125850-f62d-11f1-9673-001c424f9cc5` | заполненная ссылка | `Узбек` (ссылка) | **PASS** |
| N3-B setIfNotNull+deser | строка Национальность, результат deserialized | ссылка установлена | `Узбек` (ссылка) | **PASS** |
| N3-C null→noop | `(null, Объект.Национальность=Узбек)` | операнд не изменён | `Узбек` | **PASS** |

Дополнительно — `_setIfNotNull` с типом ссылки, скрипт [qa_acn3_setifnotnull_ref_null.bsl](qa_acn3_setifnotnull_ref_null.bsl):

| Подтест | ЗначениеСвойства | Итог |
|---------|-----------------|------|
| X1 | `Null` | **PASS** |
| X2 | `Неопределено` | **PASS** |
| X3 | строка (non-null) | **PASS** |

---

## Чеклисты

- **Общий (CHECKLIST.md):** 10/10
  - [x] Роль и промпт совпадают (QA)
  - [x] Все AC-N1..N3 покрыты явными кейсами
  - [x] Happy-path: AC-N1 (serialize заполненной ссылки) и AC-N3-A/B (roundtrip)
  - [x] Граничные значения: пустая ссылка, Null, Неопределено
  - [x] Негативные кейсы: null/Неопределено в `_setIfNotNull` → no-op
  - [x] Пароли/токены не в логах
  - [x] Регресс smoke: connectorapi 200 на все прогоны (5 прогонов итого)
  - [x] Нет debug-вывода в ответах
  - [x] Форвард создан

---

## Дефекты

**Новых дефектов нет.**

Информационно:

- **[minor / стилевое / CR-замечание]** `_ПреобразоватьНациональность` размещена вне `#Область СистемныеМетоды` (в отличие от `_setIfNotNull`). Алгоритмически не влияет. Зафиксировано в CR-форварде тимлиду — устранить в рамках технического долга.

---

## Возврат

- **Аналитику:** нет вопросов по ТЗ
- **Архитектору:** нет архитектурных дефектов
- **Разработчику:** нет кодовых дефектов
- **Тимлиду:** AC-N1..N3 прошли, готово к приёмке

---

## Артефакты QA

| Файл | Описание |
|------|----------|
| [qa_acn1_n2_nacionalnost_serialize.bsl](qa_acn1_n2_nacionalnost_serialize.bsl) | BSL: AC-N1 + AC-N2 (serialize) |
| [qa_acn3_nacionalnost_deser_setifnotnull.bsl](qa_acn3_nacionalnost_deser_setifnotnull.bsl) | BSL: AC-N3-A/B/C (deserialize roundtrip + null→noop) |
| [qa_acn3_setifnotnull_ref_null.bsl](qa_acn3_setifnotnull_ref_null.bsl) | BSL: AC-N3-X1/X2/X3 (_setIfNotNull logic, тип ссылки) |

---

```
OCS-17217 teamlead
@knowledgebase/team/crew/teamlead/PROMPT.md
@ЗУПХХ/OCS-17217/20261212_171100_OCS-17217_QA-FORWARD-TEAMLEAD-nationalnost-helper.md
```
