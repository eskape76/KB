# Diff: `edp_incoming_reference` — ххJSON (hrm_dev) vs вики

Источник вики: pageId `579704756` v18 · макет: `CommonTemplate.ххJSON_edp_incoming_reference`  
Обновление ххJSON: 03.08.2026 (OCS-16900) — добавлены поля/ветки из вики, существующие в 1С сохранены.

## Ветки (массивы в `body`)

| Ветка | Вики | ххJSON hrm_dev | Статус |
|---|---|---|---|
| `compensation_component_type` | есть | есть | совпадает |
| `management_category` | есть | есть | совпадает |
| `position_level` | есть | есть | совпадает (+ даты из вики) |
| `position_role` | есть | есть | совпадает |
| `territory` | есть | есть | совпадает |
| `bonus_type` | есть | есть | совпадает |
| `positions` | есть | есть | суперсет 1С (есть description + поля только 1С) |
| `grade` | есть | есть | совпадает |
| `band` | есть | есть | совпадает |
| `functional_area` | есть | есть | добавлено из вики |
| `position_group` | есть | есть | добавлено из вики |
| `regional_coefficient` | есть | есть | добавлено из вики |
| `office_affiliation` | есть | есть | добавлено из вики |
| `edp_vibe_city` | нет (только outgoing) | есть | оставлено (OCS-16927) |

## Поля: оставшиеся отличия (намеренно)

| Путь | Вики | ххJSON | Комментарий |
|---|---|---|---|
| `positions[].is_management_position` | нет | да | только в 1С, сохранено |
| `positions[].mds_id` | нет | да | только в 1С, сохранено |
| `edp_vibe_city[]` | нет в incoming | да | только в 1С, сохранено |

`ххModel_edp_incoming_reference` и менеджеры `_ИзвлечьСсылки` / `СоответствиеМенеджеров` — ещё не трогали (только документирующий JSON-контракт).
