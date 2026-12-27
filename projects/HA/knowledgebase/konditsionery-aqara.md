---
title: Кондиционеры Aqara USA и CN — быстрое включение и выключение
tags:
- home-assistant
- cursor-агенты
visibility: private
---

# Кондиционеры Aqara USA и CN — быстрое включение и выключение

Кондиционеры учётных записей **Aqara USA** и **Aqara CN** в Home Assistant (интеграция `aqara_cloud`). Все перечисленные кондиционеры находятся в Доминиканской Республике (часовой пояс `America/Santo_Domingo`). На 2026-12-27 в Home Assistant пять кондиционеров: три в Aqara USA (главная спальня, гостиная, кабинет) и два в Aqara CN (спальня Полины, спальня Саши).

Универсальные ИК-пульты: каждая команда отправляется один раз сервисом `button.press`. Состояние кнопки — время последнего нажатия (`unknown`, если нажатий ещё не было). Датчик открытия панели у кондиционеров Aqara USA: `on` — панель открыта (кондиционер включён), `off` — закрыта, `unavailable` — датчик недоступен. Кондиционер Midea управляется через сущность `climate.konditsioner_midea`.

## Быстрый доступ

| Кондиционер | Включить | Выключить | Состояние |
|---|---|---|---|
| Главная спальня (USA) | `button.konditsioner_glavnaia_spalnia_usa_vkliuchit` | `button.konditsioner_glavnaia_spalnia_usa_vykliuchit` | `binary_sensor.konditsioner_glavnaia_spalnia_usa_otkrytie` |
| Гостиная (USA) | `button.konditsioner_gostinaia_vkliuchit` | `button.konditsioner_gostinaia_vykliuchit` | `binary_sensor.konditsioner_gostinaia_usa_otkrytie` |
| Кабинет (USA) | `button.konditsioner_vkliuchit` | `button.konditsioner_vykliuchit` | `binary_sensor.datchik_konditsionera_dvizhenie` |
| Спальня Полины, Midea (CN) | `climate.turn_on` → `climate.konditsioner_midea` | `climate.turn_off` → `climate.konditsioner_midea` | `climate.konditsioner_midea` |
| Спальня Саши (CN) | `button.spalnia_sashi_vkliuchit` | `button.spalnia_sashi_vykliuchit` | Отдельного датчика нет |

Кнопки (`button.*`) нажимаются сервисом `button.press`.

## Главная спальня (USA)

Включить:

```bash
curl -sS -X POST -H "Authorization: Bearer $HA_TOKEN" -H "Content-Type: application/json" \
  -d '{"entity_id":"button.konditsioner_glavnaia_spalnia_usa_vkliuchit"}' \
  "$HA_URL/api/services/button/press"
```

Выключить:

```bash
curl -sS -X POST -H "Authorization: Bearer $HA_TOKEN" -H "Content-Type: application/json" \
  -d '{"entity_id":"button.konditsioner_glavnaia_spalnia_usa_vykliuchit"}' \
  "$HA_URL/api/services/button/press"
```

- Шлюз: Шлюз М200 Главная спальня.
- Охлаждение: `button.konditsioner_glavnaia_spalnia_usa_okhlazhdenie`
- Осушение: `button.konditsioner_glavnaia_spalnia_usa_osushenie`
- Вентилятор AUTO: `button.konditsioner_glavnaia_spalnia_usa_fan_auto`
- Датчик панели: `binary_sensor.konditsioner_glavnaia_spalnia_usa_otkrytie`, батарея: `sensor.konditsioner_glavnaia_spalnia_usa_batareia`
- Температура и влажность: `sensor.temperatura_glavnaia_spalnia_usa_temperatura`, `sensor.temperatura_glavnaia_spalnia_usa_vlazhnost`
- Ночное автоматическое выключение в `packages/ac_usa.yaml` на главную спальню не распространяется.
- 2026-12-27 включение проверено: Home Assistant принял команду, после обновления датчик панели изменился с `off` на `on`.

## Гостиная (USA)

Включить:

```bash
curl -sS -X POST -H "Authorization: Bearer $HA_TOKEN" -H "Content-Type: application/json" \
  -d '{"entity_id":"button.konditsioner_gostinaia_vkliuchit"}' \
  "$HA_URL/api/services/button/press"
```

Выключить:

```bash
curl -sS -X POST -H "Authorization: Bearer $HA_TOKEN" -H "Content-Type: application/json" \
  -d '{"entity_id":"button.konditsioner_gostinaia_vykliuchit"}' \
  "$HA_URL/api/services/button/press"
```

- Шлюз: Шлюз М200 Гостиная.
- Охлаждение: `button.konditsioner_gostinaia_okhlazhdenie`
- Осушение: `button.konditsioner_gostinaia_osushenie`
- Вентилятор AUTO: `button.konditsioner_gostinaia_fan_auto`
- Датчик панели: `binary_sensor.konditsioner_gostinaia_usa_otkrytie`, батарея: `sensor.konditsioner_gostinaia_usa_batareia`
- Температура и влажность: `sensor.temperatura_gostinaia_usa_temperatura`, `sensor.temperatura_gostinaia_usa_vlazhnost`
- Ночное выключение: `automation.vykliuchenie_konditsionera_gostinaia_usa`.

## Кабинет (USA)

Кнопки кабинета не содержат названия комнаты в `entity_id`.

Включить:

```bash
curl -sS -X POST -H "Authorization: Bearer $HA_TOKEN" -H "Content-Type: application/json" \
  -d '{"entity_id":"button.konditsioner_vkliuchit"}' \
  "$HA_URL/api/services/button/press"
```

Выключить:

```bash
curl -sS -X POST -H "Authorization: Bearer $HA_TOKEN" -H "Content-Type: application/json" \
  -d '{"entity_id":"button.konditsioner_vykliuchit"}' \
  "$HA_URL/api/services/button/press"
```

- Шлюз: Шлюз М200 Кабинет.
- Охлаждение: `button.konditsioner_okhlazhdeni` (без последней «е» в идентификаторе)
- Осушение: `button.konditsioner_osushenie`
- Датчик панели: `binary_sensor.datchik_konditsionera_dvizhenie` (несмотря на название, это датчик открытия панели), батарея: `sensor.datchik_konditsionera_batareia`
- Температура и влажность: `sensor.kabinet_temperatura`, `sensor.kabinet_vlazhnost`; также датчик присутствия FP300: `sensor.ai_mnogomernyi_datchik_prisutstviia_liudei_fp300_temperatura`, `sensor.ai_mnogomernyi_datchik_prisutstviia_liudei_fp300_vlazhnost`
- Розетка в кабинете: `switch.smart_plug_us`, мощность `sensor.smart_plug_us_moshchnost`, энергия `sensor.smart_plug_us_energiia`. Ночная автоматизация выключает её вместе с кондиционером кабинета.
- Ночное выключение: `automation.vykliuchenie_konditsionera_i_smart_plug_usa`.

## Спальня Полины — Midea (CN)

Сущность: `climate.konditsioner_midea`. Шлюз: Шлюз М200 Спальня Полины.

Включить в последнем режиме:

```bash
curl -sS -X POST -H "Authorization: Bearer $HA_TOKEN" -H "Content-Type: application/json" \
  -d '{"entity_id":"climate.konditsioner_midea"}' \
  "$HA_URL/api/services/climate/turn_on"
```

Выключить:

```bash
curl -sS -X POST -H "Authorization: Bearer $HA_TOKEN" -H "Content-Type: application/json" \
  -d '{"entity_id":"climate.konditsioner_midea"}' \
  "$HA_URL/api/services/climate/turn_off"
```

Включить охлаждение:

```bash
curl -sS -X POST -H "Authorization: Bearer $HA_TOKEN" -H "Content-Type: application/json" \
  -d '{"entity_id":"climate.konditsioner_midea","hvac_mode":"cool"}' \
  "$HA_URL/api/services/climate/set_hvac_mode"
```

Установить температуру:

```bash
curl -sS -X POST -H "Authorization: Bearer $HA_TOKEN" -H "Content-Type: application/json" \
  -d '{"entity_id":"climate.konditsioner_midea","temperature":24}' \
  "$HA_URL/api/services/climate/set_temperature"
```

- Режимы `climate.set_hvac_mode`: `off`, `cool` (охлаждение), `heat` (нагрев), `auto`, `fan_only` (вентиляция), `dry` (осушение). Выбор любого режима, кроме `off`, включает кондиционер.
- Температура: 17–30 °C, шаг 1 °C.
- Вентилятор: `climate.set_fan_mode`, параметр `fan_mode`: `auto`, `low`, `medium`, `high`.
- Состояние хранится в `climate.konditsioner_midea`: `off` или текущий режим; атрибуты `temperature` и `fan_mode`. Это последнее состояние ИК-пульта по данным Aqara; `current_temperature` не заполняется.
- Температура и влажность в комнате: `sensor.datchik_temperatury_i_vlazhnosti_spalnia_p_temperatura`, `sensor.datchik_temperatury_i_vlazhnosti_spalnia_p_vlazhnost`.

## Спальня Саши (CN)

Включить:

```bash
curl -sS -X POST -H "Authorization: Bearer $HA_TOKEN" -H "Content-Type: application/json" \
  -d '{"entity_id":"button.spalnia_sashi_vkliuchit"}' \
  "$HA_URL/api/services/button/press"
```

Выключить:

```bash
curl -sS -X POST -H "Authorization: Bearer $HA_TOKEN" -H "Content-Type: application/json" \
  -d '{"entity_id":"button.spalnia_sashi_vykliuchit"}' \
  "$HA_URL/api/services/button/press"
```

- Шлюз: Шлюз М200 Спальня Саши.
- Охлаждение: `button.spalnia_sashi_okhlazhdenie`
- Осушение: `button.spalnia_sashi_osushenie`
- Вентилятор AUTO: `button.spalnia_sashi_fan_auto`
- Вентилятор MAX: `button.spalnia_sashi_fan_max`
- Температура 24 °C: `button.spalnia_sashi_temp_24`
- Температура 25 °C: `button.spalnia_sashi_temp_25`
- Универсальный ИК-пульт не возвращает состояние кондиционера; отдельного датчика открытия панели в Home Assistant нет.
- Температура и влажность в комнате: `sensor.spalnia_sashi_temperatura`, `sensor.spalnia_sashi_vlazhnost`.

## Проверка состояния

С Mac используются `HA_URL` и `HA_TOKEN` из `~/.zshrc`. Сначала можно проверить датчик панели. После команды подождать несколько секунд и обновить датчик: плановый опрос Aqara идёт раз в 5 минут.

```bash
curl -sS -X POST -H "Authorization: Bearer $HA_TOKEN" -H "Content-Type: application/json" \
  -d '{"entity_id":"binary_sensor.konditsioner_glavnaia_spalnia_usa_otkrytie"}' \
  "$HA_URL/api/services/homeassistant/update_entity"

curl -sS -H "Authorization: Bearer $HA_TOKEN" \
  "$HA_URL/api/states/binary_sensor.konditsioner_glavnaia_spalnia_usa_otkrytie"
```

Для другого кондиционера подставить сущность из столбца «Состояние» таблицы быстрого доступа. Успешный ответ на `button.press` означает, что ИК-команда отправлена; у кондиционеров Aqara USA фактическое включение или выключение подтверждает датчик панели.

## Ночное автоматическое выключение (USA)

Пакет: `/Users/eskape/Documents/Cursor/HA/packages/ac_usa.yaml`. Каждый час в :05 с 21:05 до 05:05 по времени `America/Santo_Domingo`, а также по ручному событию:

- Гостиная — событие `ac_usa_manual_off_gostinaia`.
- Кабинет и Smart Plug — событие `ac_usa_manual_off_kabinet_and_plug`. Сначала выключается `switch.smart_plug_us`, если она включена.

ИК-команда «Выключить» отправляется, если датчик панели `on` или `unavailable`. Если включить кондиционер в гостиной (USA) или кабинете (USA) ночью, ближайший запуск автоматизации его выключит.

При массовой недоступности устройств Aqara см. `projects/HA/knowledgebase/runbook-ipsec-ha-egress-dominicana.md`.
