# OCS-16900 — DEVELOPER-SUMMARY (connector triggers / макет 20260803)

**Jira:** https://jira.hh.ru/browse/OCS-16900  
**Дата:** 04.08.2026 (Europe/Moscow)  
**Эталон:** `hrm_dev`  
**Статус:** макет готов в git; залит на `hhhrm_vm`; файловая + metadata самопроверка ok

**Форвард CR:** `OCS-16900/20260804_022226_OCS-16900_DEVELOPER-FORWARD-CODEREVIEW-connector-triggers.md`

---

## Изменённые / созданные файлы

| Файл | Действие |
|------|----------|
| `hrm_dev/DataProcessors/КоннекторВсеСправочники/Templates/КоннекторНастройкиEDP_Settings_20260803.xml` | создать |
| `…/КоннекторНастройкиEDP_Settings_20260803/Ext/Template.txt` | создать (копия 20260727 + правка reference) |
| `hrm_dev/DataProcessors/КоннекторВсеСправочники.xml` | ChildObjects: Template `…_20260803` |
| `OCS-16900/listfile_partial_load_connector_triggers.txt` | listfile |

`ххИнтеграцияEDP` / Model / `20260727` — не трогались.

---

## Суть правки `edp_incoming_reference`

- Удалены `objectType` / `preProcess` для `ххУровениДолжностей` (0 вхождений в файле).
- Добавлены `ххУровеньДолжности`, FA, PG, RC (+ парные preprocess, prefix как в ТЗ).
- ЗСО: ветвление role/office + criteria OR (ADR-004 вариант A); строки владельца дословно с VM.
- Прочие участники JSON — без изменений (parse-equal к `20260727`).

---

## Самопроверка

### Файловая (выполнена)

- Diff участников: только `edp_incoming_reference`.
- `ххУровениДолжностей` в `20260803` → 0.
- Params: 22 → 28; ZSO preprocess содержит `office_affiliation` и OR criteria.

### connectorapi / partial load (`hhhrm_vm`, 04.08.2026)

1. Parent xml (ChildObjects) — отдельно  
2. Template xml + Template.txt — отдельно (совместная заливка parent+template давала segfault DESIGNER)  
3. Metadata: макет `КоннекторНастройкиEDP_Settings_20260803` есть; `ххУровениДолжностей` в тексте = 0; `office_affiliation` есть  

Импорт в `КоннекторУчастники` — после merge / по решению владельца (admin).

---

## Чеклист

- [x] Новый макет + ChildObjects
- [x] Только reference-блок
- [x] 0× `ххУровениДолжностей`
- [x] ADR-004 текст preprocess
- [x] Без правок Model/BSL EDP
- [x] Partial load VM + проверка метаданных
