# Постановка: Telegram — ежедневная сводка и аварийные алерты

Инфраструктура (бот, туннель, интеграция) готова. **Реализация v1 внедрена 2026-11-30.**

Связанные материалы:
- `telegram-eskapetownhouse-bot.md` — бот, chat_id, канон `telegram_bot.send_message`, entity реализации
- `ipsec-office-dominicana.md` — egress HA через Доминикану

---

## Контекст

Удалённый дом в РФ (инстанс HA на колло, `172.20.0.190`).  
Основной риск: **поломка котла / остановка отопления**.

Существующая логика (уже в HA, не ломать без нужды):
- в **Главной спальне** и **Спальне Арины** автоматизации держат t ≥ **20 °C**;
- при похолодании включается отопление = розетка **`switch.batarei`** (электрические батареи).

Нужно: контроль «с телефона» через Telegram — суточная сводка + мгновенные аварии.

---

## Цель

1. **Ежесуточная сводка** в Telegram (личное: chat `302906436` / entity `notify.eskape_eskape`).
2. **Аварийные сообщения** при опасном похолодании в контролируемых комнатах.
3. **Контроль связи** датчиков (котёл, батареи, температуры): предупреждение в сводке (> 2 ч) и авария (> 3 ч).

Канал доставки (обязательно, не `target`):

```yaml
action: telegram_bot.send_message
data:
  chat_id:
    - 302906436
  message: "…"
  parse_mode: plain_text
```

---

## 1. Аварийные сообщения — холод

### Условие

| Комната | Порог | Entity | Смысл |
|---------|-------|--------|-------|
| Главная спальня | **ниже 19 °C**, 5 мин | `sensor.temperatura_glavnaia_spalnia_temperatura` | общий холод |
| Спальня Арины | **ниже 19 °C**, 5 мин | `sensor.arina_temperatura_temperatura` | общий холод |
| Тамбур | **ниже 10 °C**, 5 мин | `sensor.temperatura_tambur_temperatura` | открыта дверь на улицу |
| Гостевая спальня | **ниже 10 °C**, 5 мин | `sensor.temperatura_gostevaia_temperatura` | тёплый пол не справляется (`switch.teplyi_pol_gostevaia`) |

### Поведение (как сделано)

- Отдельные автоматизации на комнату, `mode: single`.
- После отправки — `delay: 01:00:00` (антифлуд **60 мин** на комнату).
- В тексте: комната, t°, `switch.batarei`, `switch.kotel`; пиктограммы и абзацы.

### Вне скоупа v1 (опционально позже)

- Алерт «сутки 0 циклов батарей при уличной/комнатной прохладе».
- Алерт «батареи не включились при t < 20».
- Алерт «котёл 0 W / розетка котла off» длительно.

---

## 1bis. Авария / предупреждение — связь с датчиками

Контроль по `last_updated` (отдельного `last_seen` нет):

| Метка | Entity |
|-------|--------|
| Батареи | `sensor.batarei_moshchnost` |
| Котёл | `sensor.kotel_moshchnost` |
| Главная | `sensor.temperatura_glavnaia_spalnia_temperatura` |
| Арина | `sensor.arina_temperatura_temperatura` |
| Терраса | `sensor.temperatura_terrasa_temperatura` |
| Тамбур | `sensor.temperatura_tambur_temperatura` |

| Порог | Действие |
|-------|----------|
| **> 2 ч** | ⚠️ блок в ежедневной сводке |
| **> 3 ч** | отдельная авария в Telegram (пачка одним сообщением) |

Антифлуд аварии связи: не чаще **1 раза / 3 ч** (`input_datetime.heating_telegram_last_link_alert`).  
Проверка: каждые 10 мин + при старте HA → `script.heating_telegram_check_link`.

---

## 2. Ежедневная сводка

### Когда

- **08:00 Europe/Moscow** = **01:00** локального TZ HA (`America/Santo_Domingo`, UTC−4; Москва UTC+3, дельта 7 ч).
- Сутки метрик: **скользящие 24 ч от момента выборки** (не календарный вчера МСК). В шапке: `📅 Сутки (24 ч): ДД.ММ ЧЧ:ММ–ДД.ММ ЧЧ:ММ МСК`.

### Содержание

| Метрика | Источник |
|---------|----------|
| Циклы ON батарей | `sensor.batarei_cycles_yesterday_msk` (history_stats, окно 24 ч) |
| Время ON батарей | `sensor.batarei_on_time_yesterday_msk` (history_stats, окно 24 ч) |
| Циклы / время котла (отопление) | `sensor.kotel_heating_yday` (`kotel_heating_yday.py`, окно 24 ч) |
| Сейчас батареи / котёл / W | `switch.batarei`, `switch.kotel`, `sensor.kotel_moshchnost` |
| t° комнат | Главная, Арина |
| Улица / тамбур ср·мин·макс за 24 ч | `recorder.get_statistics` за последние 24 ч |
| Энергия с 1-го числа месяца (МСК) | одна строка: сумма `change` по `*_energiia` РФ (без `sensor.smart_plug_us_energiia` / Доминикана) |
| Egress Dominicana | `binary_sensor.ha_egress_ok` / `sensor.ha_egress_*` — публичный IP, падения и downtime за 24 ч |
| Видимость / Заряд | ages по `last_updated`; 🔋 % в той же строке, если у устройства есть battery entity / `battery_level`; ⚠️ если > 2 ч |
| Аномалия | 0 циклов или ON > 20 ч |

Ориентир «нормы» (ноя 2026): **6–8 циклов/сутки**, ~1 ч ON / ~2.5–3 ч пауза.

Формат: абзацы + пиктограммы, `parse_mode: plain_text`.

---

## 3. Реализация (факт)

Пакет на Samba `//172.20.0.190/config`:

- `configuration.yaml` — `homeassistant.packages: !include_dir_named packages`
- `packages/heating_telegram.yaml`
- бэкап: `configuration.yaml.bak_20261130_heating_tg`

| Роль | Entity / id |
|------|-------------|
| Скрипт сводки | `script.heating_telegram_send_daily_summary` |
| Скрипт связи | `script.heating_telegram_check_link` |
| Авто: сводка 08:00 MSK | `automation.heating_telegram_ezhednevnaia_svodka_08_00_msk` |
| Авто: холод Главная | `automation.heating_telegram_avariia_kholod_glavnaia_spalnia` |
| Авто: холод Арина | `automation.heating_telegram_avariia_kholod_arina` |
| Авто: холод Тамбур (<10) | `automation.heating_telegram_avariia_kholod_tambur` |
| Авто: холод Гостевая (<10) | `automation.heating_telegram_avariia_kholod_gostevaia_spalnia` |
| Авто: watch связи | `automation.heating_telegram_kontrol_sviazi_datchikov` |
| Антифлуд связи | `input_datetime.heating_telegram_last_link_alert` |
| Циклы вчера MSK | `sensor.batarei_cycles_yesterday_msk` |
| ON-время вчера MSK | `sensor.batarei_on_time_yesterday_msk` |
| Age (отладка) | `sensor.heating_age_*` |
| Egress OK / IP / state | `binary_sensor.ha_egress_ok`, `sensor.ha_egress_ipify`, `sensor.ha_egress_state` |
| Egress 24h stats | `sensor.ha_egress_down_count_24h`, `sensor.ha_egress_down_time_24h` |
| Egress last down/up | `input_datetime.ha_egress_last_down`, `input_datetime.ha_egress_last_up` |
| Пакет egress | `packages/ha_egress.yaml` (+ `ha_egress_ipify.py`) |

Ручной тест сводки: Developer Tools → Actions → `script.heating_telegram_send_daily_summary`.

---

## 4. Entity map

| Роль | Entity |
|------|--------|
| Батареи | `switch.batarei` / `sensor.batarei_moshchnost` |
| Котёл | `switch.kotel` / `sensor.kotel_moshchnost` |
| Розетка котла | `switch.rozetka_kotla` / `sensor.rozetka_kotla_moshchnost` (~99 W) |
| t° Главная / Арина | `sensor.temperatura_glavnaia_spalnia_temperatura` / `sensor.arina_temperatura_temperatura` |
| t° Терраса (улица) | `sensor.temperatura_terrasa_temperatura` |
| t° Тамбур | `sensor.temperatura_tambur_temperatura` |
| Telegram | chat_id `302906436` / `notify.eskape_eskape` |

HA: `2026.11.3`, TZ **`America/Santo_Domingo`** (компенсировано в пакете, TZ не меняли).

---

## 5. Критерии приёмки

- [x] Пакет загружен, check_config valid, автоматизации `on`
- [x] Ручной тест сводки (`script.heating_telegram_send_daily_summary`) — HTTP 200, сообщение в бот
- [ ] При t < 19 (удержание ≥ 5 мин) — авария в Telegram (живой холод или временно порог)
- [x] Антифлуд заложен: холод 60 мин; связь 3 ч
- [x] Сводка раз в сутки 08:00 MSK с циклами / ON / улица·тамбур / видимость
- [x] Отправка только через `chat_id`, не `target`
- [x] KB обновлена

---

## 6. Вне скоупа

- HTTPS / NPM / DNS `ha.profaliance.ru`
- Перенос других алертов (протечка, замок, FP300)
- Telegram-группа на семью
- Смена TZ HA на `Europe/Moscow`

---

## Обновлено

2026-11-30 — постановка; реализация v1 в `packages/heating_telegram.yaml` (сводка, холод, связь, пиктограммы, терраса/тамбур).
2026-12-01 — сутки метрик → скользящие 24 ч (батареи history_stats, котёл `kotel_heating_yday.py`, улица/тамбур statistics).
2026-12-03 — блок Egress Dominicana в сводке; пакет `ha_egress.yaml` + карточка на Overview.
