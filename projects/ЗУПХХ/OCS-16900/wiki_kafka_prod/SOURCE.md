# Источник: wiki HH «Kafka - прод»

- URL: https://wiki.hh.ru/pages/viewpage.action?pageId=579704756
- pageId: 579704756
- space: HS (hh & Skillaz)
- version: 18 (на момент выгрузки)
- Выгружено: 03.08.2026 через Confluence REST + `HH_WIKI_TOKEN` (см. knowledgebase/docs/wiki-hh-confluence.md)

## Файлы

| Файл | Статус парсинга |
|------|-----------------|
| `edp.incoming_structure.wiki.json` | OK после фикса (в вики пропущена запятая после `is_maternity`) |
| `edp.incoming_employee.wiki.json` | OK |
| `edp.incoming_individual.wiki.json` | OK после нормализации NBSP |
| `edp.incoming_reference.wiki.json` | OK |
| `edp.outgoing_*.wiki.json` | OK / individual после NBSP |
| `edp_incoming_compensation` | Заголовок на странице есть, JSON-блока нет |
| `body.storage.html` | Сырой storage Confluence |
| `*.raw.txt` | Исходники битых блоков до фикса |

Файлы `*.wiki.json` — JSON-примеры из макросов code на странице.
