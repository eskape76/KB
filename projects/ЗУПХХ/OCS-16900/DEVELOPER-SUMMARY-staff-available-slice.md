# OCS-16900 — DEVELOPER-SUMMARY (staff_available slice)

**Jira:** https://jira.hh.ru/browse/OCS-16900  
**Дата:** 15.10.2026 (Europe/Moscow)  
**Эталон:** `hrm_dev`  
**Статус:** реализовано; залито на `hhhrm_vm`; selfcheck ok → code review

**Форвард CR:** [20261015_025244_OCS-16900_DEVELOPER-FORWARD-CODEREVIEW-staff-available-slice.md](./20261015_025244_OCS-16900_DEVELOPER-FORWARD-CODEREVIEW-staff-available-slice.md)

---

## Изменённые / созданные файлы

| Файл | Действие |
|------|----------|
| `hrm_dev/CommonModules/ххИнтеграцияEDP/Ext/Module.bsl` | пакет `втВидыЗанятостиПозиций`: интервальный → плоский РС + max(Период) + `минимум` (APPROVED); EXTCODE OCS-16900 с `было`/`стало` |
| `OCS-16900/zaprosnik_structure_serialize_check.query.txt` | пакет `втЗанятость` — тот же алгоритм (имя ВТ эталона сохранено) |
| `OCS-16900/connectorapi_staff_available_vt_selfcheck.bsl` | самопроверка |
| `OCS-16900/listfile_partial_load_staff_available_vt.txt` | listfile partial load |

Без правок: `_eNum_staff_available`, JSON `staff_available`, Model Expression, join на `втВидыЗанятостиПозиций`, vacant / `втЗанятостьШтатногоРасписания`.

`hrm_coz` / `hrm_dubai` — не трогал.

---

## Сверка (gap)

| Артефакт | Результат |
|----------|-----------|
| `_eNum_staff_available` | as-is: FREE / OCCUPIED / BOOKED — gap нет |
| JSON `staff_available` | ключ есть — gap нет |
| Model `_eNum_staff_available(Объект.ВидЗанятости)` | Expression есть — gap нет |
| Join `втВидыЗанятостиПозиций` по `ПозицияШтатногоРасписания` | без изменений |
| Diff тела ВТ vs APPROVED | MATCH |

---

## Самопроверка connectorapi

Профиль: `hhhrm_vm` (`hhhrm_31_karasev`), 15.10.2026.

| Шаг | Результат |
|-----|-----------|
| partial load module | DESIGNER exit=0, UpdateDBCfg ok |
| selfcheck | `успех: true`, `code: 200` |

Метрики: `строк=50`, `FREE=19`, `OCCUPIED=31`, `BOOKED=0`, `эталон_проверено=17`, `эталон_совпало=17`, `эталон_расхождений=0`.

```bash
./scripts/vm_partial_load_config.sh --profile dev \
  --listfile ~/Documents/Cursor/ЗУПХХ/OCS-16900/listfile_partial_load_staff_available_vt.txt

env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
  --profile hhhrm_vm code-file OCS-16900/connectorapi_staff_available_vt_selfcheck.bsl
```

---

## Чеклист разработчика

- [x] Запросы 1.7 / APPROVED без смены семантики
- [x] `|` в многострочных литералах
- [x] EXTCODE `было`/`стало`, закрывающий `}EXTCODE`, без `}` после email
- [x] Идентификаторы без «ё» в дельте
- [x] vacant-контур не задет
- [x] Selfcheck connectorapi после загрузки
