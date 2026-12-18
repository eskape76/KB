# OCS-16463 / HRT-532 — QA: serialize vs report на Dubai VM

**Jira:** https://jira.hh.ru/browse/OCS-16463  
**Дата прогона:** 26.06.2026 (рефакторинг идентификаторов без «ё»); 25.06.2026 (слой B ADR-003)  
**QA:** Экипаж 1С  
**Вход (последний):** `20260626_135222_OCS-16463_CODEREVIEW-FORWARD-QA-fix-yo-in-identifiers.md`  
**Code review (последний):** `CODEREVIEW-RESULT-fix-yo-in-identifiers.md` — передаю QA  
**Профиль:** `hhhrm_dubai_vm`  
**Организация:** HH Tech FZ-LLC (AED)

---

## Резолюция QA

**Готово к приёмке** (merge-ready по OCS-16463).

Слой A (FX в serializer): pass. Слой B (serializer = inline-эталон ADR-003): pass. Рефакторинг имён API без «ё» (26.06): регресс не хуже базы. Блокеров нет.

---

## Перепрогон 26.06.2026: идентификаторы без «ё»

**Изменение:** только переименование 3 экспортных API (логика без изменений):

| Было | Стало |
|------|-------|
| `_НуженПересчётВалютныйEDP` | `_НуженПересчетВалютныйEDP` |
| `_ПрименитьПересчётСуммыВалютныйEDP` | `_ПрименитьПересчетСуммыВалютныйEDP` |
| `_ПривестиСтрокиCompensationPlanКОтчёту` | `_ПривестиСтрокиCompensationPlanКОтчету` |

### 1. FX smoke

| Метрика | Ожидание | Факт | Статус |
|---------|----------|------|--------|
| code | 200 | 200 | ok |
| нужен_fx_hh_tech | Yes | Yes | ok |

### 2. Регресс serialize_vs_report

| Метрика | База 25.06 | Факт 26.06 | Статус |
|---------|------------|------------|--------|
| code | 200 | 200 | ok |
| e2e_plan_ok/fail | 154/0 | 154/0 | ok |
| report_ok/fail | 74/0 | 74/0 | ok |
| max_расх | в допуске | в допуске | ok |

Метрики **идентичны** прогону слоя B ADR-003; регресса нет.

---

## Прогон сценариев (25.06.2026, слой B ADR-003)

Перед каждым запуском:

```bash
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER
```

### 1. Smoke FX helper

```bash
python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
  --profile hhhrm_dubai_vm \
  code-file OCS-16463/connectorapi_fx_helper_smoke.bsl
```

| Метрика | Ожидание | Факт | Статус |
|---------|----------|------|--------|
| code | 200 | 200 | ok |
| нужен_fx_hh_tech | Yes | Yes | ok |
| нужен_fx_пустая_org | No | No | ok |

### 2. Основной E2E: serialize_vs_report (слой A + слой B ADR-003)

```bash
python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
  --profile hhhrm_dubai_vm \
  code-file OCS-16463/connectorapi_dubai_serialize_vs_report.bsl
```

| Метрика | Ожидание | Факт | Статус |
|---------|----------|------|--------|
| code | 200 | 200 | ok |
| Syntax error / падение СКД | нет | нет | ok |
| сотрудников | ~74 | 74 | ok |
| e2e_plan_ok | > 0 | 154 | ok |
| e2e_plan_fail | **0** | **0** | **ok (blocker)** |
| report_ok | 74 | 74 | ok |
| report_fail | **0** | **0** | **ok (blocker, ADR-003)** |
| max_расх | <= 1 | (пусто, все в допуске) | ok |
| допуск_rub | 1 | 1 | ok |

Сверка с прогоном разработчика 25.06.2026: метрики **идентичны** (`e2e_plan_ok/fail = 154/0`, `report_ok/fail = 74/0`), регресса нет.

**Диагностика слоя B:** колонки `оклад_скд`/`комп_скд` пустые (СКД не отдаёт суммы в CSV); primary pass/fail по inline-эталону ADR-003. `имена_колонок_скд` содержит «Оклад», «Компенсации».

### 3. report_sverka (информативно)

```bash
python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
  --profile hhhrm_dubai_vm \
  code-file OCS-16463/connectorapi_dubai_report_sverka.bsl
```

| Метрика | Ожидание | Факт | Статус |
|---------|----------|------|--------|
| code | 200 частично | 500 | частичный pass (известно) |
| СКД без Syntax error города | да | да (падение на блоке компенсаций, не на СКД) | ok |

Ошибка (известная): `Syntax error` на `выбор когда` в `Запрос.Текст` блока компенсаций (строка ~272). **Не blocker** VM-приёмки.

### 4. formula_sverka (регресс)

```bash
python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
  --profile hhhrm_dubai_vm \
  code-file OCS-16463/connectorapi_dubai_formula_sverka.bsl
```

| Метрика | База 25.06 | Факт QA | Статус |
|---------|------------|---------|--------|
| code | 200 | 200 | ok |
| сотрудников_hh_tech | 74 | 74 | ok |
| helper_нужен_fx_hh_tech | да | да | ok |
| макс_расх_оклад | 3296273 | 3296273 | ok (без регресса) |

### 5. Шифрование (информативно)

Smoke с реальным AES на Ubuntu не выполнялся. Ограничение среды (COM) — **не блокер** VM-приёмки FX при `Шифрование = Ложь` в тест-скриптах.

---

## Критерии готовности (форвард QA)

| # | Критерий | Статус |
|---|----------|--------|
| 1 | Code review = «передаю QA» | ok |
| 2 | Сценарии 1–2 на `hhhrm_dubai_vm`, протокол в артефакте | ok |
| 3 | Слой A: `e2e_plan_fail = 0` | **ok** |
| 4 | Слой B: `report_fail = 0` (ADR-003) | **ok** |
| 5 | formula_sverka — регресс не хуже базы | ok |
| 6 | Артефакт `QA-RESULT-serialize-vs-report-vm.md` | ok |
| 7 | Таблица АП1–АП7 обновлена | см. ниже |

---

## Покрытие критериев приёмки (АП1–АП7)

| АП | Критерий (кратко) | Статус | Комментарий |
|----|-------------------|--------|-------------|
| **АП1** | FX + сверка с отчётом | **ok** | Слой A: `e2e_plan_fail=0` (154 строк). Слой B: `report_fail=0` (74 сотр.) — inline-эталон ADR-003 |
| **АП2** | history old/new по ADR-002 | ok | без изменений vs прогон QA 25.06 (ранний форвард) |
| **АП3** | org без `ХХ_Валюта` — as-is | ok | `hhhrm_31_karasev`, ПВХ нет |
| **АП4** | structure без изменений | ok | scope вне FX |
| **АП5** | 16464 + FX без регресса | ok | слой A 0 fail |
| **АП6** | `bonus.percent` без FX | ok | без изменений |
| **АП7** | non-oklad path, форс-реэкспорт | **частично** | non-oklad на plan покрыт слоями A+B; форс-реэкспорт — по runbook после prod |

---

## Чеклисты

| Чеклист | Результат | Примечание |
|---------|-----------|------------|
| Общий QA (`team/crew/qa/CHECKLIST.md`) | 20/24 | Негатив: неверный token / параллельный запуск не в scope форварда. Граничные: 74 сотр. HH Tech |
| Эталон connector (`experiences/connector/REVIEW-CHECKLIST.md`) | 3/5 smoke | Happy-path E2E + JSON round-trip (слои A+B). Token smoke — вне прогона |

---

## Дефекты

Blocker / major / minor по коду **не выявлены** в scope итерации 25.06 (слой B ADR-003).

### Известные ограничения (не дефекты QA-итерации)

1. **[minor] report_sverka:** code 500 на блоке компенсаций (`выбор когда` в executeCode).
2. **[minor] СКД город:** `ГородЗапросом` вместо `ххПремирование.ПолучитьГород...` — сверку сумм не ломает.
3. **[info] Шифрование:** prod AES — только Windows; VM-тест с `Шифрование=Ложь`.
4. **[info] PFOT-запрос в продукте шире фильтров inline-эталона СКД** — на HH Tech не проявилось (review).

---

## Негативные кейсы (дополнительно к ТЗ)

| Кейс | Результат |
|------|-----------|
| Org HH Tech без FX (пустая валюта) | `нужен_fx_пустая_org = No` — ok |
| Переменные пароля connector в env сброшены | прогоны без ошибки auth — ok |
| Повторный прогон serialize_vs_report | метрики стабильны vs база разработчика |
| СКД: Syntax error `ПолучитьГород...` | **не воспроизводится** после правки `ГородЗапросом` |
| Слой B: inline-эталон vs JSON при допуске 1 RUB | все 74 сотр. ok, max_расх пуст |

---

## Маршрутизация

| Получатель | Действие |
|------------|----------|
| **Тимлид** | merge-ready: форвард `20260626_135513_OCS-16463_QA-FORWARD-TEAMLEAD-acceptance-merge-ready.md` |
| **Разработчик** | возврат **не требуется** |
| **Архитектор** | ADR-003 закрыт на VM; форс-реэкспорт — по runbook |
| **Аналитик** | при смене формулировки АП7 (форс-реэкспорт) |

---

## Связанные файлы

- `OCS-16463/20260626_135513_OCS-16463_QA-FORWARD-TEAMLEAD-acceptance-merge-ready.md`
- `OCS-16463/20260626_135222_OCS-16463_CODEREVIEW-FORWARD-QA-fix-yo-in-identifiers.md`
- `OCS-16463/CODEREVIEW-RESULT-fix-yo-in-identifiers.md`
- `OCS-16463/20260625_205922_OCS-16463_CODEREVIEW-FORWARD-QA-layer-b-adr003.md`
- `OCS-16463/CODEREVIEW-RESULT-layer-b-methodology.md`
- `OCS-16463/ADR-003-serialize-vs-report-test.md`
- `OCS-16463/DEVELOPER-SUMMARY.md`

**Чат Cursor:** `OCS-16463 qa`
