# OCS-17171 — RC изменения контракта `edp_*_reference`: grade / band

**Jira:** https://jira.hh.ru/browse/OCS-17171  
**Дата:** 10.11.2026 (Europe/Moscow)  
**Статус:** release candidate (черновик для согласования с EDP / Forehr)  
**Топик(и):** `edp.incoming_reference` и зеркально `edp.outgoing_reference` (ветки `body.grade[]`, `body.band[]`)

---

## Источник as-is (Forehr)

- Wiki: https://wiki.hh.ru/pages/viewpage.action?pageId=579704756 («Kafka - прод»)
- pageId `579704756`, version **18** (22.07.2026, Сулейманов Гаджимурад)
- Локальный снимок: `OCS-16900/wiki_kafka_prod/edp.incoming_reference.wiki.json` (и outgoing-близнец)

В Forehr сейчас у `grade` / `band` только идентификация + code/name. Новых полей (`start_date`, `*_edp_id`, вилки, `number`, `range_type`) на странице нет.

---

## As-is (Forehr, сейчас)

### `grade[]`

```json
{
  "id_1c": "424e4567-e89b-12d3-a456-426614174000",
  "edp_id": "524e4567-e89b-12d3-a456-426614174000",
  "is_delete": false,
  "event_type": "CREATE",
  "code": "GRD_001",
  "name": "Grade 10"
}
```

### `band[]`

```json
{
  "id_1c": "624e4567-e89b-12d3-a456-426614174000",
  "edp_id": "724e4567-e89b-12d3-a456-426614174000",
  "is_delete": false,
  "event_type": "CREATE",
  "code": "BAND_001",
  "name": "Band A"
}
```

---

## To-be (RC, как уже реализовано в 1С)

Источник канона 1С: макет `ххJSON_edp_incoming_reference` + Model `ххModel_edp_incoming_reference` (круг OCS-17171, QA зелёный).

Старые ключи (`id_1c` … `name`) не переставляются. Новые поля добавляются в хвост элемента массива.

### `grade[]` (RC)

```json
{
  "id_1c": "424e4567-e89b-12d3-a456-426614174000",
  "edp_id": "524e4567-e89b-12d3-a456-426614174000",
  "is_delete": false,
  "event_type": "CREATE",
  "code": "GRD_001",
  "name": "Grade 10",
  "start_date": "2026-01-01",
  "end_date": "",
  "functional_area_edp_id": "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee",
  "position_group_edp_id": "11111111-2222-3333-4444-555555555555",
  "position_level_edp_id": "66666666-7777-8888-9999-000000000000",
  "band_edp_id": null,
  "minimum_value": 1500.5,
  "average_value": 2500.25,
  "maximum_value": 3500.75,
  "number": 9,
  "range_type": "FIXED"
}
```

### `band[]` (RC)

```json
{
  "id_1c": "624e4567-e89b-12d3-a456-426614174000",
  "edp_id": "724e4567-e89b-12d3-a456-426614174000",
  "is_delete": false,
  "event_type": "CREATE",
  "code": "BAND_001",
  "name": "Band A",
  "start_date": "2026-01-01",
  "end_date": ""
}
```

---

## Таблица полей (delta)

### `grade[]` — новые поля

| JSON | Тип / формат | Обязательность (МД 1С) | Комментарий |
|------|--------------|------------------------|-------------|
| `start_date` | string `yyyy-MM-dd`; пустая дата → `""` | обязателен | дата начала |
| `end_date` | string `yyyy-MM-dd`; пустая → `""` | нет | дата окончания |
| `functional_area_edp_id` | string(36) UUID EDP | обязателен | ссылка на FA |
| `position_group_edp_id` | string(36) | обязателен | ссылка на PG |
| `position_level_edp_id` | string(36) | обязателен | ссылка на level |
| `band_edp_id` | string(36) или `null` | нет | ссылка на band; если не задан - `null` |
| `minimum_value` | number | нет | сырое число, без шифрования |
| `average_value` | number | нет | сырое |
| `maximum_value` | number | нет | сырое |
| `number` | number (целое) | нет | номер грейда |
| `range_type` | string | нет | тип вилки, строка (не enum-ссылка) |

### `band[]` — новые поля

| JSON | Тип / формат | Обязательность | Комментарий |
|------|--------------|----------------|-------------|
| `start_date` | string `yyyy-MM-dd`; пустая → `""` | нет | дата начала |
| `end_date` | string `yyyy-MM-dd`; пустая → `""` | нет | дата окончания |

---

## Совместимость / ожидания к EDP

1. Backward-compatible для потребителей, которые читают только старые ключи: новые поля в хвосте.
2. 1С уже сериализует/десериализует полный набор (CREATE/UPDATE grade с FA/PG/level + даты/вилки; band с датами).
3. Вилки в Kafka - сырые числа (не cipher).
4. Пустая дата в JSON - пустая строка `""`, не `null`.
5. Зеркало: тот же набор полей нужен и в примере `edp.outgoing_reference` на странице Forehr (сейчас as-is совпадает с incoming).
6. Временная страница 1С (`pageId=561072525`) ещё помечает grade/band как incomplete - после принятия RC имеет смысл обновить статус.

---

## Что просим от EDP / Forehr

1. Принять RC как изменение контракта `edp.incoming_reference` / `edp.outgoing_reference` для `grade` и `band`.
2. Обновить примеры JSON на https://wiki.hh.ru/pages/viewpage.action?pageId=579704756
3. Подтвердить готовность EDP принимать/отдавать новые поля (или сообщить, какие поля пока ignore / later).

---

## Связанные артефакты 1С (уже merge-ready / в stage)

- [ARCHITECT-tz-addendum-grade-band-contract-expand.md](./ARCHITECT-tz-addendum-grade-band-contract-expand.md)
- [ARCHITECT-tz-addendum-xxjson-grade-band.md](./ARCHITECT-tz-addendum-xxjson-grade-band.md)
- [QA-RESULT-xxjson-grade-band-skeleton.md](./QA-RESULT-xxjson-grade-band-skeleton.md)
- [20261110_014547_OCS-17171_TEAMLEAD-FORWARD-OWNER-xxjson-grade-band-acceptance.md](./20261110_014547_OCS-17171_TEAMLEAD-FORWARD-OWNER-xxjson-grade-band-acceptance.md)
