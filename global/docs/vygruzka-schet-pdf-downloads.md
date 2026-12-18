# Выгрузка PDF счёта на оплату в Загрузки

Как выгрузить **печатную форму счёта** (`Документ.СчетНаОплатуПокупателю`) в PDF и положить в **`~/Downloads`**.

Проект: `v8_SelfStorage_Acc`.  
«Загрузки» = `~/Downloads` ([macos-zagruzki.md](./macos-zagruzki.md)).

## Скрипты

| Файл | Назначение |
|------|------------|
| `scripts/export_schet_pdf_via_connector.py` | CLI: номер → PDF-файл |
| `scripts/profaliance_invoice_pdf.py` | `find_invoice`, `export_invoice_pdf` (и акт реализации) |
| `scripts/connectorapi_1c.py` | HTTP к базе (`--profile ekarasev` / `profaliance` / …) |

Печать на стороне 1С → Base64 чанками через исключение-транспорт `PDFCHUNK:…` (обход лимита ответа connectorapi).

**Важно:** `Документы.СчетНаОплатуПокупателю.PDF(Ссылка)` внутри всегда ставит `НастройкиСохранения.ПодписьИПечать = Истина` — в PDF попадают факсимиле подписи/печати из карточки организации (часто устаревший гендиректор). Для пакета как в июле (только текстовые ФИО, без картинок) печатать через `УправлениеПечатью.НапечататьВФайл` с **`ПодписьИПечать = Ложь`** (команда `СчетЗаказ`). Размер PDF без факсимиле ≈ 250–260 КБ; с факсимиле часто > 500 КБ.

## Обязательный отбор

**Нельзя** искать «первые 1 по номеру» — номера `НКЦБ-…` / `00БП-…` повторяются по годам.

Минимум:

- номер;
- **дата** (день документа);
- **подстрока контрагента**;
- желательно **сумма**.

См. также [agent-post-task-verification.md](./agent-post-task-verification.md).

## CLI

```bash
cd ~/Documents/Cursor/v8_SelfStorage_Acc
python3 scripts/export_schet_pdf_via_connector.py \
  --profile ekarasev \
  "НКЦБ-000046" \
  "$HOME/Downloads/Счет на оплату № НКЦБ-000046 от 31.07.2026_НТТ.pdf" \
  --invoice-date 2026-07-31 \
  --contragent "НТТ" \
  --amount 101370
```

Параметры:

| Аргумент | Смысл |
|----------|--------|
| `--profile` | База: `ekarasev` (ИП), `profaliance` (ЦВП), … |
| `invoice_number` | Номер счёта |
| `output_pdf` | Полный путь PDF (обычно `~/Downloads/…`) |
| `--invoice-date` | `YYYY-MM-DD` |
| `--contragent` | Подстрока наименования контрагента |
| `--amount` | Сумма документа (опционально, но рекомендуется) |
| `--comment` | Подстрока комментария (опционально) |

## Важно: контрагент при экспорте PDF

`export_invoice_pdf()` по умолчанию подставляет контрагента **`Профальянс`**.  
CLI `export_schet_pdf_via_connector.py` после `find_invoice` **не** передаёт `--contragent` в экспорт → для НТТ/БИКС и др. будет `PDFCHUNK:ERR:NOTFOUND`.

Правильный вызов из Python:

```python
from datetime import date
from pathlib import Path
from profaliance_invoice_pdf import find_invoice, export_invoice_pdf

inv = find_invoice(
    profile="ekarasev",
    number="НКЦБ-000046",
    invoice_date=date(2026, 7, 31),
    contragent_substr="НТТ",
    amount=101370,
)
data = export_invoice_pdf(inv, profile="ekarasev", contragent_substr="НТТ")
Path.home().joinpath(
    "Downloads",
    "Счет на оплату № НКЦБ-000046 от 31.07.2026_НТТ.pdf",
).write_bytes(data)
```

Имя файла: номер + дата + пометка контрагента (чтобы не перепутать с одноимёнными PDF).

Нужен доступ к `office.profaliance.ru` (и пароль office при Basic).

## Акт / УПД PDF

В том же модуле: `export_realization_act_pdf` — печатная форма **«Акт»**, не УПД статус 1/2.

Для **УПД PDF** после CreateComplect из ПВС:

1. Исправить `Количество = 1` в строках реализации (часто после CreateComplect = 0).
2. Печать через `УчетНДСВызовСервера.ПолучитьНастройкиПечатиУниверсальныхПередаточныхДокументов` + `УправлениеПечатью.СформироватьПечатныеФормы("Обработка.ПечатьУПД", …)`.
3. ЦВП с СФ: макет вроде `УПДСтатус1_26`; ИП БезНДС: `УПДСтатус2_*`.

Полный чеклист ПВС → счёт/УПД/детализация: [uff-pvs-createcomplect-detalizaciya.md](./uff-pvs-createcomplect-detalizaciya.md).  
XML для Диадока — отдельно: [vygruzka-upd-xml-edo-diadoc.md](./vygruzka-upd-xml-edo-diadoc.md).

## Эталон

| Дата | База | Счёт | Контрагент | Сумма | Файл |
|------|------|------|------------|------:|------|
| 03.09.2026 | `profaliance` | 00БП-000036 | ХЭДХАНТЕР ООО | 1 072 000 | `~/Downloads/Счет на оплату № 36 от 31 августа 2026 г.pdf` |
| 10.08.2026 | `ekarasev` | НКЦБ-000046 | НТТ ООО | 101 370 | `~/Downloads/Счет на оплату № НКЦБ-000046 от 31.07.2026_НТТ.pdf` |

Связки: ЦВП счёт **036** ↔ реализация **00БП-000085** (УПД статус 1); ИП счёт **046** ↔ **НКЦБ-000043** (УПД ДОП в `УПД_ЭДО_НТТ_Июль_2026/`).