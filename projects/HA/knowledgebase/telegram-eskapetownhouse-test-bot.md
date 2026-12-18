# Telegram-бот Home Assistant — esKapeTownHouse Test

Секретный файл. Не коммитить, не публиковать.

Статус: **подключён** (2026-11-30) — отдельная UI-интеграция Polling + allowed chat ID; сводка/меню в тест-бот OK.

---

## Зачем

| Бот | Назначение |
|-----|------------|
| **esKapeTownHouse** | Прод / семья — `notify.eskape_eskape` |
| **esKapeTownHouse Test** | Песочница — `notify.eskape_test` |

С двумя ботами в HA **обязателен** `entity_id` notify-цели. Один `chat_id` без entity → `Please specify at least 1 notify entity`.

---

## Бот

| Поле | Значение |
|------|----------|
| Имя | esKapeTownHouse Test |
| Username | `@esKapeTownHouseTest_bot` |
| Ссылка | https://t.me/esKapeTownHouseTest_bot |
| Создан | 2026-11-30 |
| HA entry | `esKapeTownHouse Test` / `01M8PN262QJCTW7FJ0QN4ZMPAR` |
| Platform | Polling |
| Notify | `notify.eskape_test` |
| Event | `event.eskapetownhouse_test_update_event` |

## HTTP API token

```
8736053418:AAHdlc-JSjebv4Hy-ft4LGjO0JpRb0PxQbY
```

## Chat ID

| Поле | Значение |
|------|----------|
| chat_id | `302906436` ( Evgeniy / @eskape76 ) |
| HA subentry | Allowed chat ID → `esKape Test` |

В боте нужен `/start` (уже был — прямая отправка API OK).

---

## Пакет HA

`packages/heating_telegram_test.yaml`

| Entity | Роль |
|--------|------|
| `script.heating_telegram_test_send_summary` | сводка **МШ** (отопление) → test + клавиатура |
| `script.humidity_telegram_test_send_summary` | сводка **РД** (влажность) → test + клавиатура |
| `script.heating_telegram_test_show_menu` | меню с кнопками МШ/РД |
| `shell_command.humidity_rd_build_message` | `python3 /config/humidity_rd_summary.py` |
| `automation.heating_telegram_test_button_svodka_msh` | `📊 Сводка МШ` (+ старое `📊 Сводка`) |
| `automation.heating_telegram_test_button_svodka_rd` | `💧 Сводка РД` |
| `automation.heating_telegram_test_*` | `/svodka`, `/svodka_rd`, `/start`, `/menu` |

Движок МШ: `script.heating_telegram_send_daily_summary`  
(`notify_target: notify.eskape_test`, `attach_menu_keyboard: true`).

Движок РД: `/config/humidity_rd_summary.py` (recorder SQLite, скользящие 24 ч).  
Комнаты: Гостиная, Главная спальня, Гардероб, Кабинет, Спальня Полины, Спальня Саши.  
Рубрики: 💧 влажность → 🌡 температура → ❄️ включения.

Reply-клавиатура (с каждой сводкой и с `/menu`):

```yaml
keyboard:
  - "📊 Сводка МШ, 💧 Сводка РД"   # один ряд = горизонтально
```

---

## Отправка (канон)

```yaml
action: telegram_bot.send_message
data:
  entity_id:
    - notify.eskape_test
  message: "…"
  parse_mode: plain_text
  resize_keyboard: true
  keyboard:
    - "📊 Сводка МШ, 💧 Сводка РД"
```

---

## Обновлено

2026-11-30 — создан бот, entry в HA, subentry chat_id, пакет test, сводка уходит в тест-бот.  
2026-12-13 — кнопки `Сводка МШ` / `Сводка РД`; РД = влажность; клавиатура с каждой сводкой (тест).
