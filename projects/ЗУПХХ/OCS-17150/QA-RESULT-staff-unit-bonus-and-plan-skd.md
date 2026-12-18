# OCS-17150 — QA-RESULT: staff_unit.bonus + plan ШЕ из СКД (+ Окр)

**Jira:** https://jira.hh.ru/browse/OCS-17150  
**Дата:** 08.10.2026 01:51 (Europe/Moscow)  
**База:** `hhhrm_vm` / `hhhrm_31_karasev`  
**Резолюция:** готово к приёмке

**Вход:** [20261008_014423_OCS-17150_CODEREVIEW-FORWARD-QA-staff-unit-bonus-and-plan-skd.md](./20261008_014423_OCS-17150_CODEREVIEW-FORWARD-QA-staff-unit-bonus-and-plan-skd.md)  
**Форвард тимлиду:** [20261008_015112_OCS-17150_QA-FORWARD-TEAMLEAD-staff-unit-bonus-and-plan-skd.md](./20261008_015112_OCS-17150_QA-FORWARD-TEAMLEAD-staff-unit-bonus-and-plan-skd.md)

---

## Прогоны

| Скрипт | Результат |
|--------|-----------|
| [connectorapi_selfcheck_staff_unit_bonus_plan_skd.bsl](./connectorapi_selfcheck_staff_unit_bonus_plan_skd.bsl) (повтор QA) | `code: 200`, `все_ok: true` — [qa_selfcheck_staff_unit_rerun.out.json](./qa_selfcheck_staff_unit_rerun.out.json) |
| [qa_acceptance_staff_unit_bonus_plan_skd.bsl](./qa_acceptance_staff_unit_bonus_plan_skd.bsl) | `code: 200`, `все_ok: true` — [qa_acceptance_staff_unit_bonus_plan_skd.out.json](./qa_acceptance_staff_unit_bonus_plan_skd.out.json) |

---

## Критерии приёмки ТЗ

| # | Критерий | Статус |
|---|----------|--------|
| 1 | Аверина bonus: Квартал 120/306600.96; Год 320/817602.56; Премия/ВидБазы заполнены | ок |
| 2 | Вакантная «Младший аналитик»: год 200/472000, без стопора | ок |
| 3 | Лавренова: 120/346896 и 320/925056 | ок |
| 4 | Субботин живая ШЕ: СКД `ПроцентГод=1.5` → ТЗ `Процент=150`, сумма 750000 | ок |
| 5 | Plan ШЕ = СКД fact=false до копейки (SALARY 159688, RK/SN 47906.4, COMPENSATION 500) | ок |
| 6 | Plan = fact false; у Авериной fact true оклад сейчас = false (159688) — расхождения нет, дефекта нет | ок |
| 7 | `accrualsFromSkd=false` → legacy без кэша СКД (bonus 2 / plan 3) | ок |
| 8 | Employee plan: Окр + кэш `ДанныеСКДОтчетПоПремиям` | ок |
| 9 | Все корзины 0 → пустая ТЗ без стопора | ок |
| 10 | Diff: только `ххИнтеграцияEDP`; model/JSON/histories не трогались; EXTCODE OCS-17150 | ок |

Дополнительно: после extract ШЕ ключ `ДанныеСКДОтчетПоПремиям` отсутствует; дефолт без ключа флага → СКД-путь.

---

## Чеклисты

| Чеклист | Результат |
|---------|-----------|
| общий QA | 17/17 |
| эталон connector (happy-path extract + негативы) | 5/5 smoke QA |

---

## Дефекты

Blocker / major: нет.

Остаточные (не блокер, из CR):

1. **[nit]** сокращённый `// было:` в обёртках компоновки.
2. **[nit]** двойной `_РазмерыКорзинСКД` при выборе строки plan ШЕ.
3. **[info]** у ШЕ Авериной fact true/false по окладу совпали на срезе QA — критерий 6 закрыт через равенство plan↔false.

---

## Возврат

- аналитику: нет
- архитектору: нет
- разработчику: нет
