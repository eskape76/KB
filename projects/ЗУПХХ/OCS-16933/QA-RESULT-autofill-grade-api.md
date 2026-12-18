# OCS-16933 — результат QA (регресс после load КоннекторМодульEDP_autoFillGrade)

**Jira:** https://jira.hh.ru/browse/OCS-16933  
**Дата:** 12.08.2026 01:57 (Europe/Moscow)  
**Вход:** `20260812_015210_OCS-16933_CODEREVIEW-FORWARD-QA-load-autofill-module.md`  
**Резолюция review:** передаю QA  
**База:** `hhhrm_31_karasev` / `http://10.211.55.4/…/hs/connectorapi/autofill-grade?token=cursor`

**Переименуй чат в `OCS-16933 qa`.**

---

## Резолюция: готово к приёмке

Регресс после переноса autofill в `КоннекторМодульEDP_autoFillGrade` и смены сценария правила: **готово к приёмке**. Blocker/major нет.

**Правило в ИБ (проверено `connectorapi_qa_rule_inspect.bsl`):**

- команда: `ВыполнитьМетодМодуля` (в данных: «Выполнить метод модуля»)
- `ModuleName="EDP_autoFillGrade"; Method="AutofillGrade";`
- `ПрерватьПоОшибке = Ложь`
- активно: true, имя `autofill-grade OCS-16933`

КП1–КП4, КП6–КП9 + негативы: живой прогон OK. Stack в `reason` указывает на `ОбщийМодуль.КоннекторМодульEDP_autoFillGrade`, не на `ххИнтеграцияEDP`.

КП5: **skip с причиной** — `multiCombos=0` на текущую дату (`connectorapi_qa_multi_grade_probe.bsl`); код отдаёт массив, на фикстуре length=1.

Smoke serialize ШЕ: `_ГрейдШтатнойЕдиницыПодобрать` не менялся (как в CR/DEVELOPER-SUMMARY); отдельный e2e serialize не гонялся.

ADR/ТЗ (helper в `ххИнтеграцияEDP`) — document tail архитектору, на приёмку не блокирует.

---

## Покрытие критериев приёмки

| КП | Результат | Комментарий |
|----|-----------|-------------|
| 1 valid + RC, range на элемент, echo city | ок | 53325/67500/81675 (= raw×0.9); top-level `range` нет |
| 2 FA=null | ок | грейд найден |
| 3 empty `grade: []` | ок | orphan level `67837088-…`, `regionalCoefficient.edp_id=null` |
| 4 universal = сырая вилка | ок | 59250 / 75000 / 90750 |
| 5 несколько грейдов | skip | probe: multiCombos=0; selfcheck deferred length=1 |
| 6 missing/null обязательных | ок | missing PG/city; null PG/level/universal → 500+reason |
| 7 city=null ×1 | ок | сырая вилка, `edp_id: null` |
| 8 unknown edp | ок | PG / FA / city → 500, без `grade[]` |
| 9 broken JSON | ок | 500+reason |
| 10 контракт ≠ wiki | ок | плоский request/response; keys `number`/`edp_id`/`range` |

ФТ12 (universal=true + city не null): ок — echo city, вилка без ×RC.

Selfcheck: `python3 OCS-16933/selfcheck_autofill_grade.py` — Total 11, failed 0.

---

## Прогон

| Поле | Значение |
|------|----------|
| fa_edp | `b929c4d9-8bcd-4386-a4a7-a1e3244b0fca` |
| pg_edp | `dd9b7c46-d769-45d8-9a77-f141abbc55f5` |
| level_edp | `238989e7-8164-4d35-8e24-aa6ea43ad847` |
| rc_edp | `f3fa59b2-1176-466d-8cd8-352d89895b70` (coef 0.9) |
| raw | 59250 / 75000 / 90750 |
| orphan level | `67837088-e224-4a7e-8b5a-1e3e74a97523` |

`Duration` на успехе: есть (`36 ms`).

Неверный token: HTTP 200 + `code=500`, reason `API rules not found for token …`.

---

## Негативные кейсы (сверх ТЗ)

| Кейс | Ожидание | Факт |
|------|----------|------|
| `isUniversalPosition` строка `"true"` | 500 | 500, must be boolean |
| тело JSON-массив `[]` | 500 | 500, must be a JSON object |
| edp RC подставлен как PG | 500 | 500, Unknown edp_id (тип) |
| bad token | отказ правила | 500 rules not found |
| missing `cityEdpId` key | 500 | 500 Missing required field |
| unknown FA / city | 500 | 500, без `grade[]` |

Параллельный повтор: N/A (read-only).

---

## Чеклисты

- общий QA: **13/15** (RLS/роли N/A; параллельный запуск N/A)
- эталон connector QA smoke: **4/5** (token, happy-path, Duration; неактивное правило не гасили; JSON round-trip правила не трогали)

---

## Дефекты

Нет blocker / major.

1. [minor / skip] КП5 не закрыт данными ИБ  
   шаги: probe `count>1` по PG+level на текущую дату  
   ожидание: `grade[]` length > 1  
   факт: multiCombos=0; length=1 на фикстуре  
   рекомендация: при появлении 2+ грейдов — точечный ретест

Возврат:

- аналитику: нет
- архитектору: amend ADR-001 / диаграмма ТЗ под `КоннекторМодульEDP_autoFillGrade` + `ВыполнитьМетодМодуля` (как CR; параллельно)
- разработчику: нет

---

## Связанные файлы

- `selfcheck_autofill_grade.py`
- `connectorapi_qa_rule_inspect.bsl`
- `connectorapi_qa_multi_grade_probe.bsl`
- `connectorapi_create_autofill_grade_rule.bsl`
- `DEVELOPER-SUMMARY.md`
- `20260812_015210_OCS-16933_CODEREVIEW-FORWARD-QA-load-autofill-module.md`
