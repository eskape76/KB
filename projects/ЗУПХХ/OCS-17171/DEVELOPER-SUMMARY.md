# OCS-17171 — DEVELOPER-SUMMARY (grade/band Model + ххJSON skeleton)

**Jira:** https://jira.hh.ru/browse/OCS-17171  
**Дата:** 10.11.2026 (Europe/Moscow)  
**Эталон:** `hrm_dev`  
**Статус:** Model+helper+ххJSON залиты на `hhhrm_vm`; selfcheck serialize AP4 ok → code review

**Форвард CR:** [20261110_013729_OCS-17171_DEVELOPER-FORWARD-CODEREVIEW-xxjson-grade-band-skeleton.md](./20261110_013729_OCS-17171_DEVELOPER-FORWARD-CODEREVIEW-xxjson-grade-band-skeleton.md)  
**Предыдущий CR (приостановлен TL, superseded):** [20261110_012308_OCS-17171_DEVELOPER-FORWARD-CODEREVIEW-grade-band-contract-expand.md](./20261110_012308_OCS-17171_DEVELOPER-FORWARD-CODEREVIEW-grade-band-contract-expand.md)

**Вход этого круга:** [20261110_013056_OCS-17171_ARCHITECT-FORWARD-DEVELOPER-xxjson-grade-band-skeleton.md](./20261110_013056_OCS-17171_ARCHITECT-FORWARD-DEVELOPER-xxjson-grade-band-skeleton.md)  
**ТЗ:** [ARCHITECT-tz-addendum-xxjson-grade-band.md](./ARCHITECT-tz-addendum-xxjson-grade-band.md)  
**База Model/helper:** [ARCHITECT-tz-addendum-grade-band-contract-expand.md](./ARCHITECT-tz-addendum-grade-band-contract-expand.md)

---

## Изменённые / созданные файлы (оба круга)

| Файл | Действие |
|------|----------|
| `hrm_dev/CommonModules/ххИнтеграцияEDP/Ext/Module.bsl` | `_УстановитьЗаписьИзАктуализации` (предыдущий круг; этот круг не трогал) |
| `hrm_dev/CommonTemplates/ххModel_edp_incoming_reference/Ext/Template.xml` | новые поля + Params `grade.name` (предыдущий круг) |
| `hrm_dev/CommonTemplates/ххJSON_edp_incoming_reference/Ext/Template.txt` | **этот круг:** хвост ключей grade/band по ФТ-J3/J4 |
| `OCS-17171/listfile_partial_load_ocs17171_xxjson_grade_band.txt` | listfile только ххJSON |
| `OCS-17171/connectorapi_grade_band_contract_selfcheck.bsl` | AP4 serialize жёстко |
| `OCS-17171/connectorapi_grade_band_contract_selfcheck.out` | результат |

Не трогались в этом круге: Model / helper / wiki / ObjectModule / шифр / `Process_Entity`.

---

## Diff `ххJSON` grade/band

Старые ключи `id_1c`…`name` as-is. После `name`:

**grade:** `start_date`, `end_date`, `functional_area_edp_id`, `position_group_edp_id`, `position_level_edp_id`, `band_edp_id`, `minimum_value`/`average_value`/`maximum_value` (`0.00`), `number` (`0`), `range_type` (`"string"`).

**band:** `start_date`, `end_date`.

---

## Params `grade.name` (итог, без изменений этого круга)

```
Объект.Наименование, _УстановитьЗаписьИзАктуализации(_ЗаполнитьРеквизит(Итератор.Значение, Объект, "Наименование", Истина), Объект)
```

---

## Самопроверка connectorapi

Профиль: `hhhrm_vm`, 10.11.2026.

| Шаг | Результат |
|-----|-----------|
| partial load ххJSON | DESIGNER exit=0, UpdateDBCfg ok |
| selfcheck | `успех: true`, `code: 200` |

Метрики: `модель_ok`, `create_ok`, `update_ok`, `band_ok`, `serialize_grade_ok`, `serialize_band_ok` = true; `serialize_empty_end_seen=true`; ключи grade serialize = полный хвост ФТ-J3.

```bash
VM_CONFIG_LOAD_CV8=/opt/1cv8/arm64/8.5.1.1302/1cv8 \
  ./scripts/vm_partial_load_config.sh --profile dev \
  --listfile …/OCS-17171/listfile_partial_load_ocs17171_xxjson_grade_band.txt

env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
    --profile hhhrm_vm code-file OCS-17171/connectorapi_grade_band_contract_selfcheck.bsl
```

---

## Чеклист разработчика

- [x] роль developer / форвард ARCHITECT xxjson skeleton
- [x] Model/helper не переписаны
- [x] ххJSON хвост = ФТ-J3/J4; старые ключи не переставлены; вилки `0.00` не encrypted
- [x] selfcheck serialize AP4 ok
- [x] факт правки JSON-макета зафиксирован (EXTCODE в JSON не ставился)
