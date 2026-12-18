# OCS-17150 — QA-RESULT: full contract employee vs СКД

**Jira:** https://jira.hh.ru/browse/OCS-17150  
**Дата:** 08.10.2026 02:07 (Europe/Moscow)  
**База:** `hhhrm_vm` / `hhhrm_31_karasev`  
**Пакет:** `edp_incoming_compensation`, `ДанныеНачисленийИзСКД=Истина`, `Шифрование=Ложь`  
**Резолюция по employee:** ok

**Вход:** [20261008_015613_OCS-17150_TEAMLEAD-FORWARD-QA-full-contract-skd-serialize-mass.md](./20261008_015613_OCS-17150_TEAMLEAD-FORWARD-QA-full-contract-skd-serialize-mass.md)

---

## Прогон

| Параметр | Значение |
|----------|----------|
| Скрипт | [qa_mass_serialize_employee_vs_skd.bsl](./qa_mass_serialize_employee_vs_skd.bsl) |
| Out | [qa_mass_serialize_employee_vs_skd.out.json](./qa_mass_serialize_employee_vs_skd.out.json) |
| НаДату | конец дня среза на ВМ |
| СКД | `ххОтчетПоПремированиюСвернутый` / `ОтчетПоПремиямСвернутый`, fact=true, фильтр `Состояние=Работа` |
| Сотрудников уник | 1727 |
| Обработано | 1727 / 1727 (полный срез) |
| Сошлось | 1727 |
| Расхождений | 0 |
| Ошибок serialize | 0 |
| amount null | 0 |
| Стопоров | 0 |
| ms СКД / serialize | 802 / 70508 |
| code | 200 |

Пробный батч 10: [qa_mass_serialize_employee_vs_skd.probe10.out.json](./qa_mass_serialize_employee_vs_skd.probe10.out.json) — тоже 10/10.

---

## Сверка

Эталон: корзины СКД fact=true (формулы РК/СН/доплат как в [qa_mass_skd_vs_plan.bsl](./qa_mass_skd_vs_plan.bsl), плюс `Окр` для SALARY/COMPENSATION/PIECEWORK).

Факт: суммы из `body.employee.compensation_plan` по `compensation_type_id` ↔ канон видов `ВидыНачисленийПоКорзинамСКД`.

Histories / job_price: вне эталона mass; serialize не падал.

Расхождений в sample нет.

---

## Негативы (employee)

| Кейс | Результат |
|------|-----------|
| amount null в plan | не воспроизведён на 1727 |
| стопор сессии | 0 |
| пустой Сотрудник в срезе | в обход не включался |

---

## Вывод

Контракт serialize employee vs СКД на полном срезе Работа — **сходится до копейки**.
