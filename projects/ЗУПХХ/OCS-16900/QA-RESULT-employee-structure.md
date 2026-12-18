# OCS-16900 — результат QA (employee + structure Expression)

**Jira:** https://jira.hh.ru/browse/OCS-16900  
**Дата:** 04.08.2026 (Europe/Moscow)  
**Вход:** `20260804_050732_OCS-16900_CODEREVIEW-FORWARD-QA-employee-structure.md`  
**Резолюция CR:** передаю QA  
**База:** `hhhrm_31_karasev` / `hhhrm_vm`  
**Скрипт:** `OCS-16900/connectorapi_qa_employee_structure_acceptance.bsl`  
**Лог:** `OCS-16900/connectorapi_qa_employee_structure_acceptance.out`  
**Доп. probe АП3:** `connectorapi_qa_employee_structure_ap3_by_field.bsl` / `.out`, `…_rs_counts.out`

**Переименуй чат в `OCS-16900 qa`.**

---

## Резолюция: готово к приёмке

Критерии ТЗ employee+structure §1–12 закрыты на `hhhrm_vm`. Blocker/major нет.  
Сверка грейда: независимый эталон (как форма ШЕ) + логика отчёта «Премии свёрнутый» на ШЕ с совпадающими ключами истории — `grade_number=18`, MSK min=262500, совпали.  
Полный AES (`Шифрование=Истина`) на Ubuntu VM не гонялся (COM) — путь `_ЗашифроватьСуммуВалютныйEDP` + `staff_unit_grade` проверен при `Шифрование=Ложь` (строка числа).

---

## Покрытие критериев приёмки

| КП | Результат | Комментарий |
|----|-----------|-------------|
| 1 office filled | ок | `office_affiliation_edp_id` = edp_id ЗСО из `_ДРеквизит(..., "Территория")` |
| 2 office empty | ок | пусто, пакет без ошибки |
| 3 FA/PG/RC/level через `_EDP_ID` | ок* | Expression + совпадение с `_EDP_ID`; *на VM нет ШЕ, у которой FA/PG/RC/level из РС реально висят на позиции (см. ниже). Заполненный путь `_EDP_ID` подтверждён на grade/band/office |
| 4 пустой FA | ок | `functional_area_edp_id` пуст, пакет ok |
| 5 is_universal_position | ок | true и false |
| 6 грейд числа + шифр | ок | номер/мин/мин_msk = эталон формы; Expression с `staff_unit_grade`; ser min=`"262500"` |
| 7 grade/band ids | ок | grade_1c/edp + band_1c/edp заполнены |
| 8 без грейда | ок | при пустом FA: grade_number=0, ids пусты |
| 9 JSON gap | ок | gap-ключи есть; `last_busy_day` на месте; `is_maternity` нет |
| 10 FX регресс | ок | `staff_unit_grade`: org=Владелец, reg/nach пусто, дата сеанса; `compensation_min` остаётся Число; SCP на ШЕ не резолвится как grade (исключение ПозицияШтатногоРасписания) |
| 11 Params пусто | ок | office + scope staff_units |
| 12 EXTCODE | ок | закрыто CR; helper `_ГрейдШтатнойЕдиницы` доступен на базе |

### Сверка vs «Премии свёрнутый»

ШЕ: «Директор екатеринбургского филиала…». Ключи истории = реквизиты ШЕ.  
Отчётная логика (FA+PG+level+дата, ×1 при universal): номер 18, min MSK 262500 — совпали с serialize/эталоном формы.

### Данные VM (не дефект кода)

В РС есть по 1 записи FA/PG/level и 2 RC, но **ни одна ШЕ не ссылается** на эти объекты. Поэтому «заполненный» FA/PG/RC/level `*_edp_id` на живой ШЕ здесь не воспроизведён. Пустой путь и Expression `_EDP_ID` проверены; grade/band/office с непустым edp_id — да.

---

## Прогон

```bash
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
  --profile hhhrm_vm --timeout 600 \
  code-file OCS-16900/connectorapi_qa_employee_structure_acceptance.bsl
```

Итог: `успех=true`, `ошибки=[]`.

---

## Негативные кейсы

1. Сотрудник без «Принадлежность к офису» — `office_affiliation_edp_id` пуст (АП2).
2. ШЕ без FA — FA edp пуст, grade/band пустые/0 (АП4/АП8).
3. office Expression без `_СотрТерритория`; на выборке office ≠ territory_edp_id.
4. FX `staff_compensation_plan` на объекте ШЕ — исключение `ПозицияШтатногоРасписания` (изоляция от `staff_unit_grade`).

---

## Чеклисты

- общий QA: **13/15** (безопасность/роли N/A для Expression serialize)
- эталон connector smoke: **2/5** применимых (happy-path serialize + Params; token/Duration/неверный token вне scope)

---

## Дефекты

Нет blocker/major.

Minor / наблюдение (не блокирует):

1. [minor] На `hhhrm_vm` нет ШЕ с FA/PG/RC/level, совпадающими с объектами в РС `ххИдентификаторыEDP` — полный happy-path АП3 по заполненным FA/PG/RC/level edp_id данными не закрыт (код Expression закрыт; grade/band/office закрыты).
2. [minor] Полный AES на Linux VM недоступен (COM) — как в DEVELOPER-SUMMARY; путь шифрования при `Шифрование=Ложь` ок.

---

## Возврат

- аналитику: —
- архитектору: —
- разработчику: —

---

## Резолюция для тимлида

**Готово к приёмке.** Форвард: `OCS-16900/20260804_051422_OCS-16900_QA-FORWARD-TEAMLEAD-employee-structure.md`
