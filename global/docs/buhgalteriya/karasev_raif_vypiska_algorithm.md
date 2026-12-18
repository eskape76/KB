# Алгоритм разнесения выписки — ИП Карасева

> **Зарплатные платежи после load:** [karasev_zp_payment_documents.md](karasev_zp_payment_documents.md).  
> **Оплата от покупателей (договор, счёт, аванс):** [vypiska_oplata_pokupatelya_algorithm.md](vypiska_oplata_pokupatelya_algorithm.md) — **ИП и ЦВП**.

Ежедневно, целевая дата — **вчера**. Организация — **только ИП Карасева**, ИНН **614706147213** (не «Собственники С. ИП»).

## Счета

| Банк | Номер | Этап |
|------|-------|------|
| Райффайзен | `40802810600000014418` | **1** — сейчас |
| Модульбанк (р/с) | `40802810870010396358` | **1** после Райффа; **зарплата** — этап 2 |
| Модульбанк (карточный) | `40802810470014415062` | **1** — пополнения/оплаты картой; `--bank modul-card` |
| Альфа-Банк | `40802810302470007304` | **файл** — [karasev_vypiska_from_file.md](karasev_vypiska_from_file.md) |
| Т-Банк | `40802810200006555132` | **файл** — там же |

## Выписка из файла (без DirectBank)

Альфа и другие банки без обмена: загрузка `.txt` (1CClientBankExchange) через `scripts/karasev_alfa_load_vypiska_file.py`. Полный алгоритм — **[karasev_vypiska_from_file.md](karasev_vypiska_from_file.md)**.

## Решения (2026-06-01)

1. **Организация** — строго по ИНН `614706147213`, банковский счёт только если `Владелец = эта организация`.
2. **Автозаполнение** — включить константу `СохранятьДанныеАвтозаполненияБанковскихВыписок` + записать настройки КлиентБанк (`karasev_enable_autofill_vypiski.bsl`). Типовая БП будет копировать правки бухгалтеров в `ДанныеАвтозаполнения`.
3. **Зарплата** — только Модуль, отдельные списания с р/с (не реестры). **Этап 2**, после базового разнесения.
4. **Контрагенты** — типовая `ИдентификацияУчастниковБанковскихОпераций`: поиск по ИНН, р/с, истории; создание нового только если не найден (типовой механизм + при необходимости сервис 1С по ИНН через UI настроек).
5. **Модуль** — тот же pipeline после Райффа.

## Цепочка типовой БП

DirectBank → `СообщениеОбменСБанками` → `ПриПолученииВыписки` → `КлиентБанк.ФоноваяЗагрузка` → `СоздатьДокументыПоВыписке`.

## Скрипты

| Шаг | Файл |
|-----|------|
| Контекст (орг + счета) | `scripts/code/karasev_ip_context.bsl` |
| Включить автозаполнение | `scripts/code/karasev_enable_autofill_vypiski.bsl` |
| diagnose | `scripts/code/karasev_raif_bank51_gap_diagnostic.bsl` (остаток 51 на конец дня: `КонецДня(день)+1` сек — включая проводки 23:59:59) |
| pull (по дням) | `scripts/directbank_execute_vypiska_path1.bsl` — **медленно** для длинного периода |
| pull-range | `scripts/directbank_vypiska_range_may1_12_2026_raif_modul_karasev.bsl` — **один запрос на весь период** |
| load | `scripts/code/karasev_raif_load_vypiski_create_docs.bsl` |
| load из файла | `scripts/karasev_load_vypiska_file.py` + `scripts/code/karasev_load_vypiska_clientbank.bsl` |
| **связь ПП ↔ списания (Оплачено)** | `scripts/code/karasev_pp_spisanie_link_from_202607.bsl` — **обязательно после load**, см. [karasev_modul_pp_spisanie_link_algorithm.md](karasev_modul_pp_spisanie_link_algorithm.md) |
| enrich | `scripts/code/karasev_raif_enrich_from_payment_history.bsl` (этап 2) |
| оплата покупателей | `scripts/code/profaliance_modul_fix_incoming_payments_algorithm.bsl` — см. [vypiska_oplata_pokupatelya_algorithm.md](vypiska_oplata_pokupatelya_algorithm.md) |
| патент / 90 в реализациях | `karasev_fix_realization_patent_accounts.bsl`, `karasev_check_realization_patent_remarks.bsl` |
| оркестратор | `scripts/karasev_raif_reconcile_vypiska_daily.py` |

**После load:** типовой КлиентБанк часто создаёт/обновляет списание с `НомерВходящегоДокумента`, но **без** `ДокументОснование` = ПП → в журнале остаётся «Отправлено». Сразу запускать линк ПП. Не плодить списания вручную и не помечать на удаление дубли вслепую — типовой ищет существующий документ по ключам выписки.

## Запуск (Райфф, май 2026)

```bash
export OFFICE_EKARASEV_PASSWORD='...'

# проверить орг и счета
python3 scripts/connectorapi_1c.py --profile ekarasev code-file scripts/code/karasev_ip_context.bsl

# один раз: автозаполнение
python3 scripts/connectorapi_1c.py --profile ekarasev code-file scripts/code/karasev_enable_autofill_vypiski.bsl

python3 scripts/karasev_raif_reconcile_vypiska_daily.py diagnose
python3 scripts/karasev_raif_reconcile_vypiska_daily.py pull-range --from 2026-05-01 --to 2026-05-31
python3 scripts/karasev_raif_reconcile_vypiska_daily.py load --from 2026-05-01 --to 2026-05-31
```

**Важно:** для исторического периода (например май 2026) выписку в банк запрашивать **сразу за весь интервал** (`pull-range`), а не `pull` по дням — подневные запросы DirectBank занимают очень долго.

## Запуск (Модуль, май 2026)

```bash
python3 scripts/karasev_raif_reconcile_vypiska_daily.py reconcile-period --bank modul --from 2026-05-01 --to 2026-05-31
python3 scripts/karasev_raif_reconcile_vypiska_daily.py pull-range --bank modul --from 2026-05-01 --to 2026-05-31
python3 scripts/karasev_raif_reconcile_vypiska_daily.py load --bank modul --from 2026-05-01 --to 2026-05-31
python3 scripts/karasev_raif_reconcile_vypiska_daily.py reconcile-period --bank modul --from 2026-05-01 --to 2026-05-31
python3 scripts/karasev_raif_reconcile_vypiska_daily.py diagnose --bank modul
```

## Запуск (Модуль карточный, 40802810470014415062)

Отдельный счёт в справочнике («карточный»). Для `load` период `--to` должен покрывать **конец** интервала в ЭД (выписка 01.05–03.06 требует `--to` не раньше 03.06).

```bash
python3 scripts/karasev_raif_reconcile_vypiska_daily.py reconcile-period --bank modul-card --from 2026-05-01 --to 2026-06-02
python3 scripts/karasev_raif_reconcile_vypiska_daily.py pull-range --bank modul-card --from 2026-04-15 --to 2026-06-02
python3 scripts/karasev_raif_reconcile_vypiska_daily.py load --bank modul-card --from 2026-04-15 --to 2026-06-10
python3 scripts/karasev_raif_reconcile_vypiska_daily.py reconcile-period --bank modul-card --from 2026-05-01 --to 2026-06-02
```

Оплаты с карты (Yandex Plus и т.п.) — на **р/с Райфф** раньше вручную (`fix_karasev_raif_239_post.bsl`); новые операции идут с карточного счёта Модуля.

## Этапы

**Этап 1 (сейчас):** Райфф + Модуль — pull, load, diagnose, автозаполнение, контрагенты типовым идентификатором.

**Этап 1б:** поступления «Оплата от покупателя» — [vypiska_oplata_pokupatelya_algorithm.md](vypiska_oplata_pokupatelya_algorithm.md) (договор, счёт на оплату, 62.02 «Не погашать», реализация на этапе 2). Профиль `ekarasev`.

**НДС в поступлениях (ИП — не плательщик):** организация на **УСН**, `ПлательщикНДС = нет`, ожидаемая ставка в расшифровке — **Без НДС**. После load:

```bash
python3 scripts/karasev_raif_reconcile_vypiska_daily.py fix-vat      # проставить Без НДС, где пусто
python3 scripts/karasev_raif_reconcile_vypiska_daily.py check-vat    # замечания оператору
python3 scripts/karasev_raif_reconcile_vypiska_daily.py post-load    # fix-vat + алгоритмы + check-vat
```

Если ставка в поступлении **20%/10%/5%** при неплательщике — **не менять автоматически**, вывести `ЗАМЕЧАНИЕ` оператору (`karasev_check_incoming_vat_remarks.bsl`).

**Патент и счета 90 в реализациях:** ИП на **УСН + ПСН**. Действующий патент 2026 — **Патент 2026-01** (№ 5047260001041, 01.01–31.12.2026). ОКВЭД патентной деятельности — **62.01** (основной ОКВЭД организации + `ДополнительныеКодыОКВЭД2`).

| Условие | Шапка документа | Счёт доходов | Счёт расходов |
|---------|-----------------|--------------|---------------|
| услуга подпадает под ОКВЭД патента | «Патент» + **Патент 2026-01** | **90.01.2** | **90.02.2** |
| услуга непатентная / нет патента на дату | без патента | **90.01.1** | **90.02.1** |

ОКВЭД строки: из номенклатуры (`КодОКВЭД2` / `КодОКВЭД`), если пусто — основной ОКВЭД организации.

```bash
python3 scripts/karasev_raif_reconcile_vypiska_daily.py fix-patent    # проставить патент и 90.01/90.02
python3 scripts/karasev_raif_reconcile_vypiska_daily.py check-patent  # замечания оператору
```

Входит в `post-load`. Скрипты: `karasev_fix_realization_patent_accounts.bsl`, `karasev_check_realization_patent_remarks.bsl`. Период: с **01.05.2026**.

**Этап 2:** зарплатные списания Модуля по **[karasev_zp_payment_documents.md](karasev_zp_payment_documents.md)**.

## Выплаты сотрудникам Модуль (кратко)

Полный алгоритм: **[karasev_zp_payment_documents.md](karasev_zp_payment_documents.md)**.

| Вид | Ведомость в шапке | Проводки | Ручная |
|-----|-------------------|----------|--------|
| **Зарплата** | **Обязательно** (`ВедомостьНаВыплатуЗарплаты`, сотрудник + сумма) | 70/51 типовое | Нет |
| **Компенсация** | **Обязательно** (отдельная ведомость на компенсацию; в базе до load) | 73.03/51 | Да |

Скрипт: `scripts/code/karasev_modul_fix_payments_algorithm.bsl`. После `load` — запускать снова. Поиск документов: **номер + дата** (коллизии НКЦБ по годам).

**Не трогать:** подотчёт (71.01 / «Перечисление подотчетному лицу»), даже при `ЗПМодульБанк` в назначении; уже **проведённые и подтверждённые выпиской** документы (`SKIP проведён` / `SKIP подотчёт`).
