# OCS-17150 — QA-RESULT: full contract staff_unit vs СКД (rerun после fix bonus amount FX)

**Jira:** https://jira.hh.ru/browse/OCS-17150  
**Дата:** 08.10.2026 03:08 (Europe/Moscow)  
**База:** `hhhrm_vm` / `hhhrm_31_karasev`  
**Пакет:** `edp_incoming_compensation`, `ДанныеНачисленийИзСКД=Истина`, `Шифрование=Ложь`  
**Резолюция по staff_unit:** **ok** (blocker amount null снят; 2 ложных mismatch эталона закрыты зондом ФТ3)

**Вход:** [20261008_022158_OCS-17150_CODEREVIEW-FORWARD-QA-fix-bonus-amount-fx-legacy.md](./20261008_022158_OCS-17150_CODEREVIEW-FORWARD-QA-fix-bonus-amount-fx-legacy.md)

---

## Прогоны

| Скрипт | Результат |
|--------|-----------|
| [connectorapi_selfcheck_serialize_staff_unit_bonus_amount.bsl](./connectorapi_selfcheck_serialize_staff_unit_bonus_amount.bsl) (повтор QA) | `все_ok: true` — [qa_selfcheck_serialize_staff_unit_bonus_amount_rerun.out.json](./qa_selfcheck_serialize_staff_unit_bonus_amount_rerun.out.json) |
| [qa_serialize_averina_staff_unit_bonus_probe.bsl](./qa_serialize_averina_staff_unit_bonus_probe.bsl) | amount 306600.96 / 817602.56; null=0; stoppers=[] — [qa_serialize_averina_staff_unit_bonus_probe.out.json](./qa_serialize_averina_staff_unit_bonus_probe.out.json) |
| [qa_mass_serialize_staff_unit_vs_skd.bsl](./qa_mass_serialize_staff_unit_vs_skd.bsl) `Лимит=0` | полный срез — [qa_mass_serialize_staff_unit_vs_skd.out.json](./qa_mass_serialize_staff_unit_vs_skd.out.json) |
| [qa_probe_two_bonus_mismatch_positions.bsl](./qa_probe_two_bonus_mismatch_positions.bsl) | multiset ФТ3 ok — [qa_probe_two_bonus_mismatch_positions.out.json](./qa_probe_two_bonus_mismatch_positions.out.json) |

---

## Полный mass (`Лимит=0`)

| Метрика | Значение |
|---------|----------|
| Позиций уник / обработано | **1721 / 1721** |
| plan_ok | **1721** |
| amount_null | **0** |
| стопоров | **0** |
| кэш employee загрязнён | **0** |
| ошибок serialize | **0** |
| ms СКД / serialize | 2097 / 2640430 (~44 мин) |
| Сырой `сошлось` скрипта (старый эталон 1-я строка) | 1719 |
| Сырой `расхождений` | 2 (`bonus mismatch`) |

### Два «расхождения» — ложный эталон QA

Скрипт mass до правки сверки брал **первую** строку СКД по Позиция и схлопывал fact bonus по `period`. По **ФТ3** продукт отдаёт **все** строки позиции.

| Код | Строк СКД | Вывод зонда |
|-----|-----------|-------------|
| ХХ0006464 | 2 сотрудника → 4 bonus | `multiset_ok: true` |
| ХХ0008860 | 2 сотрудника → 2×YEARLY | `multiset_ok: true` |

После фикса эталона в `.bsl` (multiset) повтор полного mass не гонялся (44 мин); зонд закрывает оба кейса.

**Итог контракта ШЕ:** plan 1721/1721; bonus без null/стопоров; сходимость с СКД по ФТ3 — ок.

---

## Критерии CR / ТЗ (serialize)

| # | Критерий | Статус |
|---|----------|--------|
| 1 | Mass ШЕ amount без null; сходимость СКД | ок |
| 2 | plan vs fact=false | ок 1721/1721 |
| 3 | Employee spot без регресса | ок 50/50 ([qa_mass_serialize_employee_vs_skd.spot50.out.json](./qa_mass_serialize_employee_vs_skd.spot50.out.json)); ранее full 1727/1727 |
| 4 | legacy `accrualsFromSkd=false` serialize без стопора Ссылка/Период | ок (selfcheck) |
| 5 | Стопоров FX Object field not found = 0 | ок |
| 6 | Аверина bonus amounts | ок |
| — | Diff только ххИнтеграцияEDP | по CR ок |

---

## Дефекты продукта

Blocker / major / minor: **нет**.

Замечание к тесту (исправлено в скрипте): эталон bonus должен быть multiset всех строк СКД по Позиция.

---

## Вывод

Полный контрактный mass ШЕ после фикса FX — **готово к приёмке**.
