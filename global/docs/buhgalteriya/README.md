# Бухгалтерия ИП Карасева

> Каноническая копия каталога `v8_SelfStorage_Acc/documents/Бухгалтерия`. Код и скрипты — в **v8_SelfStorage_Acc**. Runbook Профальянс: [profaliance-komplekt-dokumentov-ip-karaseva.md](../profaliance-komplekt-dokumentov-ip-karaseva.md).

Темы:

| Тема | Документ |
|------|----------|
| ИП Карасева ↔ ООО БИКС | [karasev-biks-ooo.md](karasev-biks-ooo.md) |
| ИП Карасева ↔ ООО ЦВП (Профальянс) | ниже · runbook [profaliance-komplekt…](../profaliance-komplekt-dokumentov-ip-karaseva.md) · **март–апр 2026** [karasev-profaliance-mar-apr-2026.md](karasev-profaliance-mar-apr-2026.md) |
| **Личная коммуналка с р/с ИП** | [kommunalka-ip-karaseva.md](kommunalka-ip-karaseva.md) · runbook [kommunalka-create-send-directbank-ip-karaseva.md](../kommunalka-create-send-directbank-ip-karaseva.md) · драфт [kommunalka/draft_pp_2026-05.md](kommunalka/draft_pp_2026-05.md) |
| **Договор в платёжках (общее правило)** | [pp-dogovor-kontagenta.md](pp-dogovor-kontagenta.md) — «Оплата поставщику» → только договор с поставщиком; иначе счёт как договор; Анцифоров, ИП↔ЦВП, коммуналка |
| **Контроль ИНН / плательщик / р/с в ПП** | [pp-kontrol-vladelca-inn-schetov.md](pp-kontrol-vladelca-inn-schetov.md) — шаблон только той же орг.; `ТекстПлательщика`/`ИННПлательщика` перезаписывать; инцидент Чумак→ЕКЦБ-000006 |
| **DirectBank: выписки и остатки** | [directbank-ip-karaseva.md](directbank-ip-karaseva.md) |
| **Выписка из файла (ClientBankExchange)** | [karasev_vypiska_from_file.md](karasev_vypiska_from_file.md) — Альфа и банки без Директ |
| **Оплата от покупателя / поставщику после load** | [vypiska_oplata_pokupatelya_algorithm.md](vypiska_oplata_pokupatelya_algorithm.md) — ИП и ЦВП: покупатели; **ЦВП:** поставщики |
| **Промпт разнесения выписки ЦВП** | [prompt-raznesenie-vypiski-profaliance.md](prompt-raznesenie-vypiski-profaliance.md) |
| **Карточный Модуль ЦВП → подотчёт Волчанского (71 + АО)** | [profaliance-modul-card-volchansky-podotchet.md](../profaliance-modul-card-volchansky-podotchet.md) |
| **НДС ЦВП с 2026 (канон)** | [profaliance-nds-politika.md](../profaliance-nds-politika.md) — ИТС облагается 5% в сумме; без НДС только лицензии на ПП 1С |
| **ИТС HH: план помесячных реализаций с авг 2026** | [план_реализаций_ИТС_HH_с_августа_2026.md](план_реализаций_ИТС_HH_с_августа_2026.md) · [csv](план_реализаций_ИТС_HH_с_августа_2026.csv) |
| **Кассовые чеки / АО ЦВП (почта + 1С + ФНС)** | [kassovye-cheki-pochta-avansovye-otchety-cvp.md](../kassovye-cheki-pochta-avansovye-otchety-cvp.md) — Mail Exchange, QR, чек подотчётника, эталон Ozon |
| **Создание ПП (ИП + ЦВП, общий runbook)** | [sozdanie-platezhnyh-porucheniy-ekarasev-profaliance.md](../sozdanie-platezhnyh-porucheniy-ekarasev-profaliance.md) |
| **ЦВП → ИП Анцифоров (ПП, Модульбанк)** | [cvp-pp-antsiforov.md](cvp-pp-antsiforov.md) |
| **ЗП: ПП, списания, ведомости, проводки (Модуль)** | **[karasev_zp_payment_documents.md](karasev_zp_payment_documents.md)** — главный документ · **70 vs 73:** ручная корректировка только на компенсацию связи |
| **1С-Отчетность: обновить по ИП Карасевой** | [obnovit-otchetnost-ip-karaseva.md](obnovit-otchetnost-ip-karaseva.md) — фраза агента: «Обнови отчётность ИП Карасевой» |
| **Отзыв бухгалтера после разнесения банка (05.06.2026)** | [helpdesk-bank-review-ip-karaseva-2026-06-05.md](helpdesk-bank-review-ip-karaseva-2026-06-05.md) · xlsx в [karasev_bank_errors_2026-06-05/](karasev_bank_errors_2026-06-05/) |
| **Отзыв бухгалтера ЦВП, выписки августа (11.09.2026)** | [helpdesk-113071-vypiski-avgust-2026.md](helpdesk-113071-vypiski-avgust-2026.md) · заявка [113071](https://helpdesk.debet51.ru/Task/View/113071) · вложения [helpdesk-113071/](helpdesk-113071/) |

---

# ИП Карасева ↔ ООО ЦВП (Профальянс)

Локальная база знаний по ежемесячному документообороту между **ИП Карасева Н.Н.** и **ООО «Центр Внедрения Профальянс»** (ЦВП).

## Базы 1С и connectorapi

| Роль | Профиль `connectorapi_1c.py` | Публикация |
|------|------------------------------|------------|
| Счета, реализации (УПД) | `ekarasev` | `http://office.profaliance.ru/v8_EKarasev_Acc/hs/connectorapi/execquery` |
| Платёжные поручения, PDF во вложениях | `profaliance` | `http://office.profaliance.ru/v8_Profaliance_Acc/hs/connectorapi/execquery` |

HTTP Basic: `jobDataTransfer`, пароль — `OFFICE_EKARASEV_PASSWORD`.

## Схема документооборота

```mermaid
sequenceDiagram
    participant IP as ИП Карасева (ekarasev)
    participant CVP as Профальянс (profaliance)

    IP->>IP: 2× Счёт на оплату (разные банк. счета ИП)
    IP->>IP: 2× Реализация на основании счёта
    IP->>IP: Печать счёта → PDF
    CVP->>CVP: 2× Платёжное поручение (счёт ЦВП в Модульбанке)
    CVP->>CVP: Вложение PDF счёта к каждой платёжке
```

**Договор в текстах:** `202506-01 от 09.06.2025`.

**Контрагент в ИП:** `ЦЕНТР ВНЕДРЕНИЯ ПРОФАЛЬЯНС ООО`.

**Контрагент в ЦВП (ПП):** `ИП Карасева Надежда Николаевна`.

**Договор в шапке ПП:** `Договор 202506-01 от 09.06.2025` — обязательно (см. [pp-dogovor-kontagenta.md](pp-dogovor-kontagenta.md)).

## Типовой пакет на месяц

С **марта 2026** — формат B (счёт 1 строка / акт по заявкам Jira + ЭДО-пакеты). До февраля включительно — формат A (две «зеркальные» линии). Подробно: [profaliance-komplekt-dokumentov-ip-karaseva.md](../profaliance-komplekt-dokumentov-ip-karaseva.md), пакет [karasev-profaliance-mar-apr-2026.md](karasev-profaliance-mar-apr-2026.md).

Обычно **два комплекта** на месяц (разные р/с ИП и/или разные темы):

| Линия | Банк на счёте ИП (СтруктурнаяЕдиница) | Оплата из ЦВП |
|-------|----------------------------------------|---------------|
| 1 | Райффайзен `40802810600000014418` | Модульбанк `40702810770010387389` |
| 2 | Модульбанк ИП `40802810870010396358` | тот же счёт ЦВП |

**Месяц услуги** — в содержании строк и в назначении ПП; реквизит `Комментарий` документа **не заполнять** без просьбы владельца.

### Расчёт суммы

Сумма = **часы × 3 000 ₽**, часы с шагом **0,25**. Worklog для закрывающих ЦВП: без `g.aksenov`, если не сказано иначе.

### Даты документов

- Дата счетов/реализаций в ИП: **рабочий день** (не сб/вс); вторая пара — **+12 часов**.
- Платёжки в ЦВП: **текущая дата** сеанса; вторая — **+2 минуты**.
- **Назначение платежа:** обязательно `за <Месяц> г.` на отдельной строке. См. [profaliance-komplekt…](../profaliance-komplekt-dokumentov-ip-karaseva.md#назначение-платежа-в-пп-цвп-обязательно).
- **ЭДО:** счёт + акт одним пакетом (`СоздатьПакетДокументовЛокально`); подпись/отправка обычно вручную.

## Скрипты автоматизации (репозиторий v8_SelfStorage_Acc)

| Файл | Назначение |
|------|------------|
| `scripts/code/create_karasev_profaliance_jan2026.bsl` | Создание 2 счетов + 2 реализаций в ИП (шаблон — январь 2026) |
| `scripts/code/create_karasev_profaliance_feb2026.bsl` | Создание 2 счетов + 2 реализаций в ИП (февраль 2026, +5 % к январю) |
| `scripts/code/create_karasev_profaliance_mar_apr2026_4kits.bsl` | Формат B: 4 комплекта март–апрель 2026 |
| `scripts/run_profaliance_mirror.py` | Зеркальные ПП + PDF (manifest, проверка контрагента/р/с) |
| `scripts/run_profaliance_mirror_jan2026.py` | Обёртка на manifest январь 2026 |
| `scripts/run_profaliance_mirror_feb2026.py` | Обёртка на manifest февраль 2026 |
| `scripts/profaliance_invoice_pdf.py` | Поиск счёта ИП + PDF (не по номеру без даты) |
| `scripts/reattach_profaliance_pp_pdfs_jan2026.py` | Замена PDF во вложениях оплаченных ПП |
| `scripts/fix_profaliance_pp_attachment_names.py` | Имя файла: Наименование + очистка битого Описание |
| `scripts/code/fix_profaliance_pp_naznachenie_karasev.bsl` | Месяц услуг в назначении платежа ПП ЦВП |
| `scripts/export_schet_pdf_via_connector.py` | Выгрузка PDF по номеру счёта (чанками через connectorapi) |
| `scripts/queries/karasev_profaliance_*.txt` | Запросы для сверки |
| `scripts/queries/profaliance_platpor_*.txt` | Платёжки и вложения |

Запуск пакета (после правки месяца/часов в BSL):

```bash
cd ~/Documents/Cursor/v8_SelfStorage_Acc
python3 scripts/connectorapi_1c.py code-file scripts/code/create_karasev_profaliance_jan2026.bsl
python3 scripts/run_profaliance_mirror_jan2026.py
```

## Проверка

**ИП Карасева:**

```bash
python3 scripts/connectorapi_1c.py query \
  'выбрать Счета.Номер, Счета.Дата, Счета.СуммаДокумента, Счета.Комментарий from Документ.СчетНаОплатуПокупателю Счета где Счета.Комментарий подобно "%Январь 2026%" и Счета.Контрагент.Наименование подобно "%Профальянс%"'
```

**ЦВП:**

```bash
python3 scripts/connectorapi_1c.py --profile profaliance query-file scripts/queries/profaliance_platpor_karaseva_6m.txt
python3 scripts/connectorapi_1c.py --profile profaliance query-file scripts/queries/profaliance_platpor_files_6m.txt
```

## Артефакты PDF

Каталог: `documents/Бухгалтерия/karasev_profaliance_YYYY-MM/` — печатные формы счетов после выгрузки.

## Пакет «Январь 2026» (создан 01.06.2026)

| Документ | Номер | Сумма | Часы × 3000 |
|----------|-------|-------|-------------|
| Счёт (Райффайзен) | НКЦБ-000030 | 440 250 | 146,75 |
| Счёт (Модульбанк ИП) | НКЦБ-000031 | 471 750 | 157,25 |
| Реализация | НКЦБ-000027 | 440 250 | → счёт 030 |
| Реализация | НКЦБ-000028 | 471 750 | → счёт 031 |
| ПП ЦВП | 00БП-000149 | 440 250 | 01.06.2026, PDF приложен |
| ПП ЦВП | 00БП-000150 | 471 750 | 01.06.2026 (+2 мин), PDF приложен |

Счёт **НКЦБ-000068** (сентябрь 2025) — по договорённости **не закрываем**.

## Пакет «Февраль 2026» (создан 01.07.2026)

Сумма **+5 %** к январю при кратности часов 0,25: 146,75→154,00 ч; 157,25→165,00 ч.

| Документ | Номер | Сумма | Часы × 3000 |
|----------|-------|-------|-------------|
| Счёт (Райффайзен) | НКЦБ-000037 | 462 000 | 154,00 |
| Счёт (Модульбанк ИП) | НКЦБ-000038 | 495 000 | 165,00 |
| Реализация | НКЦБ-000035 | 462 000 | → счёт 037 |
| Реализация | НКЦБ-000036 | 495 000 | → счёт 038 |
| ПП ЦВП | 00БП-000180 | 462 000 | 01.07.2026, PDF приложен |
| ПП ЦВП | 00БП-000181 | 495 000 | 01.07.2026 (+2 мин), PDF приложен |

Manifest: `documents/Бухгалтерия/karasev_profaliance_2026-02/manifest.json`

## Пакет «Март–апрель 2026» (формат B, чат 09.08.2026)

| Месяц | Счета / акты | Суммы | ПП ЦВП / ЭДО |
|-------|--------------|-------|--------------|
| Март | 042–043 / 039–040 | 606 000 + 602 250 | ПП 236–237; ЭДО-пакеты |
| Апрель | 044–045 / 041–042 | 403 500 + 390 750 | даты **07.08.2026**; ЭДО-пакеты; ПП ещё нет |

Канон: [karasev-profaliance-mar-apr-2026.md](karasev-profaliance-mar-apr-2026.md). Manifests: `karasev_profaliance_2026-03/`, `karasev_profaliance_2026-04/`.

## Ручной порядок (без скриптов)

1. В ИП: скопировать последний парный счёт → сменить месяц в комментарии и содержании, сумму/часы, банковский счёт → провести.
2. Реализация: «Создать на основании» счёта → провести.
3. Печать счёта → PDF.
4. В ЦВП: скопировать платёжку на тот же контрагент → **договор контрагента** + назначение платежа (договор, месяц, номер счёта) → провести.
5. Вложения на платёжке: присоединить PDF (`Счет на оплату № … от ….pdf`).

## Проверка после автоматизации

После скриптов — **сверка факта** (контрагент, дата, р/с, сумма), не только «код 200». См. [knowledgebase/docs/agent-post-task-verification.md](../../knowledgebase/docs/agent-post-task-verification.md).

Известная ошибка (исправлена 01.06.2026): PDF по `Номер = НКЦБ-000030` без даты брал счёт **2019** (не ЦВП). Экспорт только с датой + «Профальянс».

## См. также

- `knowledgebase/docs/connectorapi-endpoints.md` — URL и профили
- `knowledgebase/docs/agent-post-task-verification.md` — чеклист отчёта агента
- `knowledgebase/docs/profaliance-komplekt-dokumentov-ip-karaseva.md` — runbook Профальянс
