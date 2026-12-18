# DirectBank (1С Директ): выписки и остатки ИП Карасева

База: **ИП Карасева** (`connectorapi_1c.py`, профиль `ekarasev` по умолчанию).

## Счета

| Банк | Номер счёта | DirectBank |
|------|-------------|------------|
| Райффайзен | `40802810600000014418` | да |
| Модульбанк | `40802810870010396358` | да |
| **ТБанк** | `40802810200006555132` | **да** (настроено 09.08.2026) |
| Альфа-Банк | `40802810302470007304` | нет — только из файла, см. [karasev_vypiska_from_file.md](karasev_vypiska_from_file.md) |

Настройки обмена: `Справочник.НастройкиОбменСБанками`, `ПрограммаБанка = АсинхронныйОбмен`, пароли — `ЗаполнитьПаролиДирект.Получить()` или безопасное хранилище.

Запрос выписки ТБанк (один счёт за период):

```bash
python3 scripts/karasev_raif_reconcile_vypiska_daily.py pull-range \
  --bank tbank --from 2026-07-23 --to 2026-08-08
```

## Быстрый запрос «остаток сейчас»

Запросить выписку за **сегодня** в банк и прочитать **исходящий остаток** из последнего ЭД:

```bash
cd ~/Documents/Cursor/v8_SelfStorage_Acc
export OFFICE_EKARASEV_PASSWORD='...'

# выписка за день + остатки
python3 scripts/pull_directbank_vypiska_today.py

# только остатки по уже загруженным выпискам в базе
python3 scripts/pull_directbank_vypiska_today.py --balances-only

# конкретная дата
python3 scripts/pull_directbank_vypiska_today.py --date 2026-06-01
```

**Исходящий остаток** в ответе (`ИсходящийОстаток`) — остаток по выписке банка на конец периода (для запроса за один день это остаток на конец этого дня по данным банка).

## Скрипты (репозиторий)

| Файл | Назначение |
|------|------------|
| `scripts/pull_directbank_vypiska_today.py` | Обёртка: выписка за день + чтение остатков |
| `scripts/code/directbank_read_balances_raif_modul_karasev.bsl` | Только остатки из `ОбменСБанками.ДанныеВыпискиБанкаТаблицаЗначений` |
| `scripts/directbank_execute_vypiska_path1.bsl` | Одна подневная выписка (шаблон для `pull_missing_vypiski_…`) |
| `scripts/directbank_vypiska_range_may1_12_2026_raif_modul_karasev.bsl` | Период за несколько дней, оба счёта (используется `pull_directbank_vypiska_today.py` с подстановкой дат) |
| `scripts/pull_missing_vypiski_directbank_may2026.py` | Дозагрузка «дырок» по запросу `scripts/queries/vypiski_missing_may2026_karaseva_raif_modul.txt` |

Запуск BSL напрямую:

```bash
python3 scripts/connectorapi_1c.py code-file scripts/code/directbank_read_balances_raif_modul_karasev.bsl
```

## Запрос за весь период (рекомендуется)

Для разнесения истории (например май 2026) — **один** запрос DirectBank на интервал, не цикл по дням:

```bash
python3 scripts/karasev_raif_reconcile_vypiska_daily.py pull-range --bank modul --from 2026-05-01 --to 2026-05-31
python3 scripts/karasev_raif_reconcile_vypiska_daily.py pull-range --bank raif --from 2026-05-01 --to 2026-05-31
```

Основа BSL: `scripts/directbank_vypiska_range_may1_12_2026_raif_modul_karasev.bsl` (подстановка дат и одного счёта в оркестраторе).

## Подневная дозагрузка (история)

```bash
python3 scripts/pull_missing_vypiski_directbank_may2026.py --dry-run
python3 scripts/pull_missing_vypiski_directbank_may2026.py --limit 5
python3 scripts/pull_missing_vypiski_directbank_may2026.py --only-accounts 40802810600000014418
```

## Ограничения

- SMS-авторизация банка (`ExtraAuth`) — без UI сценарий падает.
- Аутентификация по сертификату в настройке — скрипт не подходит.
- Для ИП иногда нужен обход подбора `НастройкиОбменСБанками` по БИК + организации (см. комментарии в `directbank_vypiska_range_…bsl`).

## См. также

- [kommunalka-ip-karaseva.md](kommunalka-ip-karaseva.md) — платежи с этих счетов
- [knowledgebase/docs/kommunalka-create-send-directbank-ip-karaseva.md](../../../knowledgebase/docs/kommunalka-create-send-directbank-ip-karaseva.md) — **коммуналка: создать ПП и отправить в DirectBank**
- [knowledgebase/docs/directbank-otpravka-platezhnyh-porucheniy.md](../../../knowledgebase/docs/directbank-otpravka-platezhnyh-porucheniy.md) — отправка ПП в банк (алгоритм DirectBank)
- `knowledgebase/docs/connectorapi-endpoints.md` — URL office

Проверено: 09.08.2026 — ТБанк DirectBank: `pull-range --bank tbank`, сверка 51 за 23.07–08.08 совпала (исх. 6 021,22).
