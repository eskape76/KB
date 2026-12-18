# Сверка ххJSON (hrm_dev) ↔ вики «Kafka - прод»

**Заявка:** [OCS-16900](https://jira.hh.ru/browse/OCS-16900)  
**Дата сверки:** 03.08.2026  
**База макетов:** `hrm_dev`, подсистема `ххИнтеграцияEDP`  
**Эталон вики:** pageId `579704756`, version 18  

Машинный дамп: `compare_contracts.json`  
Снимки: `hrm_dev_xxJSON/`, `wiki_kafka_prod/`

## Скоуп сравнения

Сопоставлены одноимённые контракты:

| Макет ххJSON | Вики |
|---|---|
| `ххJSON_edp_incoming_structure` | `edp.incoming_structure` |
| `ххJSON_edp_incoming_employee` | `edp.incoming_employee` |
| `ххJSON_edp_incoming_individual` | `edp.incoming_individual` |
| `ххJSON_edp_incoming_reference` | `edp.incoming_reference` |

Сравнение по **структурным путям полей** (ключи JSON), не по значениям-примерам.

## Вердикт по OCS-16900

Поля из описания заявки (расширение контрактов) **уже есть в вики**, но **почти все отсутствуют в ххJSON hrm_dev**.

Поля из комментариев Саушкиной (`is_vacant` / `staff_available`) **нет ни в вики, ни в ххJSON**.

---

## 1. `edp_incoming_structure` / `ххJSON_edp_incoming_structure`

Топ-уровень совпадает: `organization`, `management_units`, `staff_units`.

### Только в вики (нет в ххJSON)

На `staff_units[]` (ядро OCS-16900):

- `functional_area_edp_id`
- `position_group_edp_id`
- `is_universal_position`
- `regional_coefficient_edp_id`
- `grade_number`
- `grade_minimum_value`
- `grade_average_value`
- `grade_maximum_value`
- `grade_minimum_value_msk`
- `grade_average_value_msk`
- `grade_maximum_value_msk`
- `grade_range_type`
- `grade_start_date`
- `is_maternity` (не из таблицы заявки, но дрейф вики↔макет)

Также в вики на `management_units` / `legal_units`: `head_employee_1c_id`, `head_staff_unit_1c_id` (вне таблицы OCS-16900).

### Уже в обоих

- `staff_units[].position_level_edp_id`
- `staff_units[].band_1c_id`, `band_edp_id`

### Только в ххJSON (нет в вики)

- `staff_units[].last_busy_day`
- `staff_units[].management_unit_position_edp_id`
- `management_units[].head_individual_edp_id`

### Из комментария к заявке, но нет нигде

- `staff_units.staff_available` (FREE / OCCUPIED / BOOKED)

---

## 2. `edp_incoming_employee` / `ххJSON_edp_incoming_employee`

### Только в вики

- `employee.office_affiliation_edp_id`

### Только в ххJSON

- `employee.vacations[]` (+ поля элемента)
- `employee.civil_law_contracts[]` (+ поля элемента)
- envelope: `source_offset_1c`

### Из комментария к заявке, но нет нигде

- `staff_unit.is_vacant` / `vacant_start_date` / `vacant_end_date`

---

## 3. `edp_incoming_reference` / `ххJSON_edp_incoming_reference`

### Только в вики (нет в ххJSON) — ядро OCS-16900

Новые ветки справочников:

- `functional_area[]` — `id_1c`, `edp_id`, `is_delete`, `event_type`, `code`, `name`, `start_date`, `end_date`
- `position_group[]` — те же поля
- `regional_coefficient[]` — те же + `coefficient`
- `office_affiliation[]` — те же поля

Дополнения существующих:

- `position_level[].start_date`, `position_level[].end_date`
- `positions[].description`

### Только в ххJSON (нет в incoming вики)

- `edp_vibe_city[]` (в вики эта ветка в **outgoing_reference**, не в incoming; следствие OCS-16927)
- `positions[].is_management_position`, `positions[].mds_id`
- envelope: `source_offset_1c`, `edp_event_id`

---

## 4. `edp_incoming_individual` / `ххJSON_edp_incoming_individual`

Почти совпадает. Мелкий дрейф:

| Только вики | Только ххJSON |
|---|---|
| `documents[].edp_id` | `residence_country`, `family[].middle_name` |
| | envelope `source_offset_1c` |

К OCS-16900 напрямую не относится.

---

## 5. Макеты ххJSON без пары в вики

| Макет | Комментарий |
|---|---|
| `ххJSON_edp_incoming_compensation` | В вики только заголовок `edp_incoming_compensation`, JSON-примера нет |
| `ххJSON_edp_incoming_employee_additional_info` | Вложенная модель 1С, не топик Kafka |
| `ххJSON_edp_postponed_event` | Внутренний контракт отложенной регистрации |

## 6. Контракты вики без макета ххJSON

Outgoing-поток (`edp.outgoing_structure|employee|individual|reference`) — в подсистеме `ххИнтеграцияEDP` макетов `ххJSON_edp_outgoing_*` нет. Для OCS-16900 (исходящие из ЗУП = `edp_incoming_*`) это ожидаемо.

---

## Сводка gap для реализации (вики есть → ххJSON нет)

### employee

1. `office_affiliation_edp_id`

### structure.staff_units

2. `functional_area_edp_id`  
3. `position_group_edp_id`  
4. `is_universal_position`  
5. `regional_coefficient_edp_id`  
6. `grade_number`  
7. `grade_minimum_value` / `grade_average_value` / `grade_maximum_value`  
8. `grade_*_value_msk` (min/avg/max)  
9. `grade_range_type`  
10. `grade_start_date`

### reference

11. ветка `functional_area`  
12. ветка `position_group`  
13. ветка `regional_coefficient` (+ `coefficient`)  
14. ветка `office_affiliation`  
15. `position_level.start_date` / `end_date`  
16. `positions.description`

### Не зафиксировано в вики (только комментарий Jira)

17. employee `is_vacant` / даты вакантности ставки  
18. structure `staff_available`

Шифрование денежных `grade_*` — отдельное требование в комментарии («как сейчас»), в JSON-ключах вики поля уже с префиксом `grade_`.
