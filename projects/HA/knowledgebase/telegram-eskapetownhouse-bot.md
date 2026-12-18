# Telegram-бот Home Assistant — esKapeTownHouse

Секретный файл. Не коммитить, не публиковать.

Статус: **работает** (2026-11-30) — UI-интеграция Polling + allowed chat ID; тест `telegram_bot.send_message` доставлен.

Egress в Telegram API идёт через туннель Офис↔Доминикана (полный интернет HA `172.20.0.190` через Starlink).  
См. `ipsec-office-dominicana.md` и общую KB `knowledgebase/docs/ipsec-office-dominicana-mikrotik.md`.

---

## Бот

| Поле | Значение |
|------|----------|
| Имя | esKapeTownHouse |
| Username | `@esKapeTownHouse_bot` |
| Ссылка | https://t.me/esKapeTownHouse_bot |
| Создан | 2026-11-29 |
| Интеграция HA | **Telegram bot** → entry `esKapeTownHouse`, platform **Polling** |
| HA host | `172.20.0.190` / UI снаружи `office.profaliance.ru:8123` |

## HTTP API token

```
9253593325:AAG5eqhwO7gYqFTgTUYTUUKW9r3FtL2VRSw
```

При компрометации: BotFather → `/revoke` → новый token → **Reconfigure** интеграции Telegram bot в HA (не YAML).

## Chat ID (семья)

| Кто | chat_id | notify | HA subentry |
|-----|---------|--------|-------------|
| Evgeniy / @eskape76 | `302906436` | `notify.eskape_eskape` | esKape esKape |
| Nadezhda Karaseva | `457404612` | `notify.nadezhda_karaseva` | Nadezhda Karaseva |

### Chat ID (личный чат Evgeniy / @eskape76)

| Поле | Значение |
|------|----------|
| chat_id | `302906436` |
| username | `@eskape76` |
| name в HA | `esKape esKape` (subentry **Allowed chat ID**) |
| type | private |
| получен | 2026-11-29 через getUpdates после `/start` |

```
CHAT_ID=302906436
```

В Telegram у бота обязательно был `/start`, иначе бот не сможет писать первым.

---

## Как настроено в HA (UI, канон)

YAML-платформа `telegram_bot` / `notify.telegram` **не используется** — конфиг через UI.

1. **Settings → Devices & services → Add integration → Telegram bot**
2. Platform: **Polling**, API key = token выше
3. На карточке интеграции **Telegram bot**:
   - entry бота: `esKapeTownHouse`
   - кнопка **+ Add allowed chat ID** → `302906436`  
     (появится subentry `esKape esKape` / Allowed chat ID)
4. Без subentry сервис отвечает:  
   `Invalid chat IDs: …. Please configure the chat IDs for esKapeTownHouse`

Экран устройства («Telegram bot» / Events / Activity) — **не** место для chat ID.  
«+ Add to…» там только для автоматизаций.

---


## Семья / Allowed chat ID (важно)

Интеграция Telegram bot в HA **не умеет «разрешить всех»** — только whitelist.

| Шаг | Что делать |
|-----|------------|
| 1 | Человек открывает https://t.me/esKapeTownHouse_bot → **Start** |
| 2 | Settings → Devices & services → **esKapeTownHouse** → **+ Add allowed chat ID** → его chat_id |
| 3 | Он снова жмёт `/start` или `/menu` → получает кнопку 📊 Сводка |

Узнать chat_id: @userinfobot / @getidsbot, либо сказать агенту после Start.

Рассылка сводок/аварий идёт **на всех** `notify.*` продового бота (кроме `notify.eskape_test`) — новых людей после шага 2 подхватывает автоматически, без правки YAML.


## Отправка сообщения (канон с 2026.x)

Параметр **`target` устарел** — с **HA 2026.9.0** перестанет работать. Repair в UI («The `target` parameter for Telegram Bot is being removed») — это **не авария**, а предупреждение о breaking change. После перехода на новый формат можно нажать **Submit**.

Использовать одно из:

| Способ | Значение |
|--------|----------|
| `entity_id` (**обязательно** при ≥2 ботах) | `notify.eskape_eskape` |
| `chat_id` | `302906436` — **недостаточно** одного chat_id, если в HA два Telegram bot |

Тестовый бот (семья не видит): `telegram-eskapetownhouse-test-bot.md` → `notify.eskape_test`.

### Developer Tools → Services

```yaml
action: telegram_bot.send_message
data:
  chat_id:
    - 302906436
  message: HA test OK
  parse_mode: plain_text
```

или через notify-entity:

```yaml
action: telegram_bot.send_message
data:
  entity_id:
    - notify.eskape_eskape
  message: HA test OK
  parse_mode: plain_text
```

`parse_mode: plain_text` — чтобы `_` и `.` в тексте не ломали разметку Telegram (иначе ошибка `Can't parse entities`).

### REST API (с Mac, нужны `HA_URL` / `HA_TOKEN` в `~/.zshrc`)

```bash
curl -sS -X POST \
  -H "Authorization: Bearer $HA_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"chat_id":[302906436],"message":"HA test OK","parse_mode":"plain_text"}' \
  "$HA_URL/api/services/telegram_bot/send_message"
```

Успех: HTTP 200 и тело `[]`. Сообщение приходит в личку `@esKapeTownHouse_bot`.

Другие сервисы домена `telegram_bot`: `send_photo`, `send_document`, `send_location`, `edit_message`, …  
В автоматизациях — `telegram_bot.send_message` с `chat_id` или `entity_id`, **не** `target`.

---

## Проверка сети (если сообщение не уходит)

С HA (Terminal add-on / SSH):

```bash
curl -sS -m 10 https://api.ipify.org; echo
# ожидается публичный IP Starlink Доминиканы (~74.244.x.x), НЕ 37.228.88.x

curl -sS -m 15 -o /dev/null -w "%{http_code}\n" https://api.telegram.org/
# ожидается 302/200, не timeout
```

Если ipify = офисный белый IP — сломан srcnat accept / IPsec policy для `172.20.0.190` (см. туннель).

---

## Legacy: фрагмент configuration.yaml (не применять)

Раньше планировался YAML; оставлен для справки. При UI-интеграции **не дублировать** в yaml — конфликт.

```yaml
telegram_bot:
  - platform: polling
    api_key: "…"
    allowed_chat_ids:
      - 302906436

notify:
  - platform: telegram
    name: telegram
    chat_id: 302906436
```

---

## Автоматизации (сводка / аварии) — внедрено 2026-11-30

Постановка: `postanovka-telegram-svodka-i-avarii.md`.  
Пакет HA: `packages/heating_telegram.yaml` (packages включены в `configuration.yaml`).

Канал: `telegram_bot.send_message` → `chat_id: 302906436` (`parse_mode: plain_text`).

| Что | Entity |
|-----|--------|
| Суточная сводка (ручной запуск) | `script.heating_telegram_send_daily_summary` |
| Проверка связи | `script.heating_telegram_check_link` |
| Сводка 08:00 MSK (= 01:00 SD) | `automation.heating_telegram_ezhednevnaia_svodka_08_00_msk` |
| Холод Главная / Арина | `automation.heating_telegram_avariia_kholod_glavnaia_spalnia` / `…_arina` |
| Холод Тамбур / Гостевая (<10 °C) | `…_tambur` / `…_gostevaia_spalnia` |
| Watch связи /10 мин | `automation.heating_telegram_kontrol_sviazi_datchikov` |
| Циклы / ON за 24 ч | `sensor.batarei_cycles_yesterday_msk` / `sensor.batarei_on_time_yesterday_msk` (скользящие 24 ч) |

---

## Кнопка «📊 Сводка»

Reply keyboard в личке бота. Показ: `script.heating_telegram_show_menu` или команды `/start` / `/menu`.
Нажатие → `automation.heating_telegram_knopka_svodka` → `script.heating_telegram_send_daily_summary`.
Также `/svodka`.

Формат keyboard для HA 2026.x: список строк-рядов, например `["📊 Сводка"]` (не матрица списков).

---

## Обновлено

2026-11-30 — UI Polling + allowed chat ID; тест OK; egress через Доминикану; канон без `target`; пакет heating_telegram (сводка/холод/связь).

2026-12-01 — сутки сводки: скользящие 24 ч (не календарный вчера МСК).
