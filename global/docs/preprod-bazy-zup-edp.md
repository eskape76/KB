# Препрод ЗУП: имена баз для EDP и коннектора

Источник: `ЗУПХХ/Сверка EDP 1C/Базы_препрод_ЗУП.md`, DM с Пашей Субботиным (`MM_DM_p_subbotin`).

Сервер 1С для всех препродов ЗУП: **`1c-dev-app-03`**.

## Имена баз (`ref`) — значение поля `source` в Kafka

В `kafkaAllowedSources` группы участников **`EDP.LocalBase`** указывают **`ref`** базы (как в строке подключения), не prod-имена.

| Контур | `ref` (препрод) | Строка подключения |
|--------|-----------------|-------------------|
| ЗУП ХХ | `preprod_hhhrm.31` | `srvr="1c-dev-app-03";ref="preprod_hhhrm.31";` |
| ЗУП ЦОЗ | `preprod_hhhrm.31_newseller` | `srvr="1c-dev-app-03";ref="preprod_hhhrm.31_newseller";` |
| ЗУП Дубай | `preprod_zup_foreign_test` | `srvr="1c-dev-app-03";ref="preprod_zup_foreign_test";` |

Пользователи хранилища (справочно): ХХ `preprod_hhhrm`, ЦОЗ `preprod_cozhrm`, Дубай `preprod_dubaihrm`.

## Регистр и варианты написания

- В DM у Паши ЦОЗ иногда как `preprod_hhhrm.31_NewSeller`; в выгрузках EDP и в настройках коннектора — **`preprod_hhhrm.31_newseller`** (нижний регистр).
- Prod-ref'ы (`hhhrm.31`, `hhhrm.31_newseller`, `zup_foreign_test`) на препрод-копиях **не использовать** в `topicsPrefix` / `fnKafkaGroup` / `kafkaAllowedSources` — иначе трафик уйдёт в бой.

## Препрод Kafka: типовые параметры `EDP.LocalBase`

| Параметр | Препрод | Прод (копия прода, не трогать) |
|----------|---------|--------------------------------|
| `topicsPrefix` | `edp.preprod.` | `edp.` |
| `fnKafkaGroup` (ХХ) | `edp.preprod.rest.1c.hhhrm_31` | `edp.rest.1c.hhhrm_31` |
| `fnKafkaGroup` (ЦОЗ) | `edp.preprod.rest.1c.hhhrm_31_NewSeller` | `edp.rest.1c.hhhrm_31_NewSeller` |
| `fnKafkaGroup` (Дубай) | `edp.preprod.rest.1c.zup_foreign` | `edp.rest.1c.zup_foreign` |

`proxyHost`: `comm-prod-kafka-rest-edp.it.pyn.ru` (и на препроде, и на проде; разделение — префикс топиков и consumer group).

## `kafkaAllowedSources` для теста обмена между тремя препродами

Пример значения параметра (все три `ref`):

```
[
{"Имя": "source", "Значение": "preprod_hhhrm.31"},
{"Имя": "source", "Значение": "preprod_hhhrm.31_newseller"},
{"Имя": "source", "Значение": "preprod_zup_foreign_test"}
]
```

Для изолированного теста одной dev-базы на VM — один source, например `hhhrm_31_karasev` (см. макет `КоннекторНастройкиEDP_LocalBase` в `hrm_dev`).

## SessionStorage на `1c-dev-app-03`

Отдельный каталог на диске `D:\Connector\` для каждой ИБ, например:

| ИБ | `SessionStorage` |
|----|------------------|
| ХХ | `D:\Connector\sessionStorageZupHH` |
| ЦОЗ | `D:\Connector\sessionStorageZupCoz` |
| Дубай | `D:\Connector\sessionStorageZupDubai` |

## Артефакты в ЗУПХХ

- `Сверка EDP 1C/Базы_препрод_ЗУП.md`, `Базы_препрод_ЗУП.json`
- `OCS-16279/preprod_EDP.LocalBase_dubai.json` — JSON группы `EDP.LocalBase` для препрода Дубай
- `hrm_dev/.../КоннекторНастройкиEDP_LocalBase` — эталон dev VM

Источник: OCS-16279, настройка препрод-контура Kafka, 2026-06.
