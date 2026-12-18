# Источник: wiki HH «Kafka - прод»

- URL: https://wiki.hh.ru/pages/viewpage.action?pageId=579704756
- pageId: 579704756
- space: HS (hh & Skillaz)
- version: 18 (на момент выгрузки)
- Выгружено: 23.07.2026 через Confluence REST + `HH_WIKI_TOKEN` (см. knowledgebase/docs/wiki-hh-confluence.md)

Файлы `*.wiki.json` — JSON-примеры из макросов страницы (порядок на странице: incoming… затем outgoing…).

## Ключевые находки по OCS-16927

### `edp.outgoing_reference` → ветка `edp_vibe_city`

Только в **outgoing** reference (в incoming reference ветки нет). Поля элемента:

- `edp_id` (string UUID)
- `is_delete` (bool)
- `event_type` (CREATE/…)
- `country_edp_id` (UUID или null)
- `name` (string)

Нет: `id_1c`, `code`.

### individual → поле `edp_vibe_city`

Строка (имя города), есть и в incoming, и в outgoing примерах.

Не `edp_vibe_city_name` (как в тексте Jira) и не `vibe_city`.

Рядом остаётся отдельное поле `city_for_inform` (строка).
