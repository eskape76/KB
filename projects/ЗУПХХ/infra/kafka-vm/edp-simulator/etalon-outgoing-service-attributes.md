# Эталон: служебные атрибуты EDP outgoing (для доработки симулятора)

Служебные атрибуты **одинаковы во всех топиках** (`outgoing_reference`, `outgoing_individual`, `outgoing_employee`, `outgoing_structure`, `outgoing_compensation`).

Доработано в `app.py` (`ensure_outgoing_service_attributes`, 2026-12-14): перед publish в outgoing всегда integer `source_offset_1c` (из incoming или Kafka offset) и новый `edp_event_id`. Ранее на УЗ уходили пакеты с `"source_offset_1c": null` → `ProcessPackages` падал на проверке offset.

## Обязательные поля `value` (служебные + body)

Источник контракта в канале «Разработка EDP-1C»: схема вложения  
https://mattermost.pyn.ru/_redirect/pl/iyitwprx47nnfbd5y1kjwcp9do  
файл `edp.incoming_reference.ocs-17171.json` (`required`):

| Поле | Тип | Комментарий |
|------|-----|-------------|
| `event_id` | uuid string | id события (как правило из incoming) |
| `event_timestamp` | date-time string | |
| `event_type` | CREATE / UPDATE / DELETE | |
| `source` | string | источник 1С |
| `source_offset_1c` | **integer, не null** | офсет пакета 1С; для ProcessPackage критичен |
| `edp_event_id` | uuid string | id события на стороне EDP (симулятор должен выдавать свой) |
| `body` | object | полезная нагрузка топика |

Kafka REST envelope (как читает 1С): `topic`, `key`, `value` (объект выше), `partition`, `offset`.

## Что доработать в симуляторе

При публикации в `edp.outgoing_*` в `value` всегда выставлять:

1. `source_offset_1c` — число из incoming (если в incoming был integer); если incoming дал `null`/нет поля — брать **Kafka offset входящего сообщения** (или свой монотонный счётчик на source+topic), но **не оставлять null**.
2. `edp_event_id` — новый UUID на каждое исходящее событие.
3. Не терять `event_id`, `event_timestamp`, `event_type`, `source` из incoming (после assign `edp_id` в body).

## Эталон 1 (компактный) — `outgoing_reference` с preprod

Источник: канал «Разработка EDP-1C», https://mattermost.pyn.ru/_redirect/pl/cqgt8zi8ffbmbphosnr68ujjua  
(Антон Павленко, kafka-console-consumer `edp.preprod.outgoing_reference`, 2026-03-13)

```json
{
  "source": "hhhrm_31_karasev",
  "body": {
    "grade": null,
    "band": null,
    "compensation_component_type": null,
    "management_category": null,
    "position_level": [
      {
        "code": "000000007",
        "name": "Expert",
        "id_1c": "37827ee8-e37b-11e9-9185-005056966bbe",
        "edp_id": "60129837-7283-431c-a36c-12dec9e0efe1",
        "is_delete": false,
        "event_type": "UPDATE"
      }
    ],
    "position_role": null,
    "territory": null,
    "bonus_type": null,
    "positions": null
  },
  "event_timestamp": "2026-03-13T14:26:40.54668",
  "event_id": "642146c6-5b0b-4aed-b219-30420c28a07f",
  "event_type": "UPDATE",
  "source_offset_1c": 2208,
  "edp_event_id": "b7632204-3676-4e1b-9883-a4b7ec135159"
}
```

## Эталон 2 (envelope) — `outgoing_structure`

Источник: канал «Разработка EDP-1C», https://mattermost.pyn.ru/_redirect/pl/xe3ewr6gn3bb8p397xqe4fi5nw  
(Евгений Карасев, вычитано из `edp.preprod.outgoing_structure`, 2026-02-11)

```json
{
  "topic": "edp.preprod.outgoing_structure",
  "key": null,
  "value": {
    "source": "hhhrm.31",
    "body": {
      "organization": null,
      "management_units": null,
      "staff_units": null
    },
    "event_timestamp": "2026-02-06T14:14:49",
    "event_id": "777d93b7-aaaa-4e5b-b33d-97fe57a4bcbb",
    "event_type": "UPDATE",
    "source_offset_1c": 0,
    "edp_event_id": "7b14de3d-383c-4a2c-af2c-272d5e57f960"
  },
  "partition": 0,
  "offset": 0
}
```

## Эталон 3 (envelope) — `outgoing_employee`

Источник: канал «Разработка EDP-1C», https://mattermost.pyn.ru/_redirect/pl/56g8geojcibc7cadxdxxmqfoso  
(Евгений Карасев, ответ EDP preprod, 2026-11-27)

```json
{
  "topic": "edp.preprod.outgoing_employee",
  "key": null,
  "value": {
    "body": {
      "employee": {
        "absences": [],
        "booking_staff_unit": null,
        "civil_law_contracts": [],
        "corporate_email": "p.lebedev@hh.ru",
        "corporate_number": "",
        "edp_id": "b958778d-032c-4a96-be5f-ae363a5822e6",
        "employee_type": "INTERNAL",
        "employment_type": "MAIN_WORK",
        "event_type": "UPDATE",
        "hired_date": "2025-06-03",
        "hr_admin_person_1c_id": "17c0c303-6d21-11f0-93c0-0050569ba819",
        "hr_admin_person_edp_id": "bc0ce768-23de-4a00-a3ee-f5f856cce2a8",
        "hr_bp_person_1c_id": "e910d40e-fbd0-11ee-930b-0050569ba819",
        "hr_bp_person_edp_id": "a589bf75-bd4e-4476-87d9-452d69a13a24",
        "hr_pp_person_1c_id": null,
        "hr_pp_person_edp_id": null,
        "id_1c": "7efa1772-403e-11f0-93ae-0050569ba819",
        "is_delete": false,
        "is_priority": true,
        "login": "p.lebedev",
        "management_unit_position_1c_id": "c974b256-fab1-11f0-9420-0050569ba819",
        "management_unit_position_edp_id": "09c19feb-0cf0-4a74-ae13-b729cd0dc195",
        "office_affiliation_edp_id": "6e0cf188-7377-44b3-9b9f-b4b2394ae9a9",
        "organization_id": "6f5cfd6d-0d4a-484b-80c6-0a0c4bfdfa8f",
        "personnel_number": "00ЗК-01346",
        "staff_unit": [
          {
            "allocation": 1,
            "end_date": null,
            "event_type": "UPDATE",
            "id_1c": null,
            "is_delete": false,
            "is_vacant": false,
            "staff_unit_edp_id": "6ce620d7-8230-47e3-959b-2b999e624ce9",
            "start_date": "2026-08-17",
            "vacant_end_date": null,
            "vacant_start_date": null
          }
        ],
        "status": "WORK",
        "termination_date": null,
        "termination_reason": "",
        "termination_type": null,
        "territory_1c_id": null,
        "territory_edp_id": null
      },
      "person": {
        "edp_id": "92400729-0252-438a-ba4b-6d5b3737cecc",
        "event_type": "UPDATE",
        "id_1c": "7efa1729-403e-11f0-93ae-0050569ba819",
        "is_delete": false
      }
    },
    "edp_event_id": "e038a189-f31f-40fa-a3de-2e37b996c748",
    "event_id": "12c31363-abe2-4c85-b2c9-ab515ac6fbfa",
    "event_timestamp": "2026-11-27T19:15:38.73885",
    "event_type": "UPDATE",
    "source": "preprod_hhhrm.31",
    "source_offset_1c": 23300
  },
  "partition": 0,
  "offset": 8434
}
```

## Ещё примеры в MM (числовой `source_offset_1c`)

| Тред | Что |
|------|-----|
| https://mattermost.pyn.ru/_redirect/pl/m6sgaip9fbgj7eyw3itx5bxgqa | incoming vs outgoing_structure, `source_offset_1c`: 6185 + `edp_event_id` |
| https://mattermost.pyn.ru/_redirect/pl/fx6677zjzjyzxq956efa94fjfe | `source_offset_1c`: 15232 |
| https://mattermost.pyn.ru/_redirect/pl/pkxinmm9iinexdiu4za1o3bsfy | фрагмент `source_offset_1c`: 48214 в outgoing structure |
| DM Субботин https://mattermost.pyn.ru/_redirect/pl/baf3dsiaf3rsif97wc3x86spmh | `edp.outgoing_structure`, `source_offset_1c`: 2488 |
