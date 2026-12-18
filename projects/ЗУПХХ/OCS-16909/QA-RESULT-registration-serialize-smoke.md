# OCS-16909 QA: Registration — smoke сериализации

**Дата:** 2026-07-21  
**База:** `hhhrm_31_karasev` (Ubuntu VM, `hhhrm_vm`)  
**Контекст:** после обновления параметров Коннектора в ИБ

Переименуйте чат в `OCS-16909 qa`.

## Резолюция: готово к приёмке (по сериализации Registration)

Ошибок сериализации по покрытым сущностям **нет** (`ok=26`, `error=0`, `skip=0`).

## Что проверено

### 1. Срез `objectType` на живой базе

Правило `EDP.Entities.Registration` найдено. Участники EDP.Topics содержат **39** триггеров `objectType`, в т.ч. OCS-16909:

- `РегистрСведенийНаборЗаписей.МестоПозицииШтатногоРасписанияВСтруктуреПредприятия`

Скрипт: `connectorapi_registration_objecttypes_dump.bsl`

### 2. Smoke `СериализоватьОбъектПоМоделиДанных` (после preprocess)

По каждому топику / уникальному набору префиксов — один sample, `Кэш.Шифрование = Ложь`.

| Топик | Кейсов | Результат |
|-------|--------|-----------|
| `edp_incoming_reference` | 9 | ok |
| `edp_incoming_individual` | 4 | ok |
| `edp_incoming_employee` | 6 | ok |
| `edp_incoming_structure` | 4 | ok |
| `edp_incoming_compensation` | 3 | ok |

Скрипт: `connectorapi_registration_serialize_smoke.bsl`

### 3. Точечно `staff_units.management_unit_*` (OCS-16909)

При вызове как в Registration (`objectStack` + `ПолучитьОбъектИзСтека`):

- `management_unit_1c_id` = UUID из регистра МестоПозиции
- `management_unit_edp_id` заполнен

Скрипт: `connectorapi_registration_mu_diag.bsl`

## Чеклисты

- общий QA: позитивный smoke сериализации — ок; негатив (битый объект / пустой sample) — не гонялся end-to-end записью в ИБ
- эталон connector: JSON serialize happy-path — ок; полный e2e Kafka Produce — вне scope этого прогона

## Дефекты

Нет blocker/major по ошибкам сериализации.

## Оговорки

1. Проверка — вызов serializer, не полный сценарий подписки `onWrite` → Kafka.
2. Документные ветки employee сериализованы через employee-sample с нужными префиксами (как после preprocess), без фактического проведения документов.
3. Первый прогон smoke без корректного `objectStack` давал пустой `management_unit` на произвольном `staff_units[0]` — артефакт теста, не продукта (подтверждено diag).

## Команды

```bash
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  CONNECTOR_TOKEN=cursor \
  python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
  --profile hhhrm_vm --timeout 600 \
  code-file OCS-16909/connectorapi_registration_serialize_smoke.bsl
```
