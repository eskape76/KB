# Коммуналка в Доминиканской Республике

Ежемесячная оплата по входящим инвойсам за два объекта (собственник Nadezhda Karaseva / Evgenii Karasev). Платежи в **DOP** из мобильного банка **Banco Santa Cruz** (Banca en Línea) — готовим текстовые блоки для копипаста при заполнении перевода.

**PDF инвойсов:** `Accounting/доминикана-инвойсы/` (помесячный архив: `…/YYYYMM/`).

## Квитанции ACH (Comprobante) → PDF

**Прямо говорить владельцу:** квитанции он сохраняет сам. Агент PDF из письма не делает. После оплаты (и в декабре тоже) сразу сказать: в Mail, учётка Google, папка `bsc.com.do`, письма `Comprobante transacción ACH` за дату платежа → **File → Export as PDF** → положить PDF в «Загрузки» или в чат. Агент сверяет и клеит с инвойсом.

Эталон сентября 2026 (`Creator: Mail`, `Producer: … Quartz PDFContext`): владелец экспортировал письма и приложил PDF; агент разложил и склеил. Так же ноябрь 2026 (04.11 три платежа, 05.11 ипотека).

Чат-эталон: [доминикана сентябрь оплата](76e5a3e8-9342-49bc-ad09-e2287ec45e1e) — после оплаты пользователь приложил 4 PDF `Banco_Santa_Cruz_Comprobante_transaccio_n_ACH*.pdf`; агент сверил суммы/получателей, положил как `Comprobante_<invoice>.pdf` и склеил `pdfunite` → `Invoice …_с_квитанцией.pdf`.

### Как экспортировать (обязательный способ)

1. Mail → Google (`eskape76@gmail.com`) → письма `notificacionesbancanet@bsc.com.do` / тема `Banco Santa Cruz: Comprobante transacción ACH`.
2. На каждом письме: **File → Export as PDF…** (не «Print» через Chrome и не скрин).
3. Загрузить PDF в чат **или** положить в `Downloads` / сразу в `Accounting/доминикана-инвойсы/YYYYMM/`.
4. Агент: разложить `Comprobante_<номер инвойса>.pdf` + склейка с инвойсом.

Проверка качества: `pdfinfo` → `Creator: Mail`, размер порядка ~100 KB, вёрстка письма нормально масштабирована на A4.

### Чего агенту не делать

- **Не** запускать `Google Chrome --headless --print-to-pdf` из процесса Cursor — Chrome падает `SIGABRT` в `TransformProcessType` / `RegisterApplication` (родитель = агент Cursor).
- **Не** подменять экспорт weasyprint/fpdf «текстовыми» или криво масштабированными PDF — в архив не класть.
- WeasyPrint/прочие рендеры — только как черновик для чтения сумм, не как архивная квитанция.

## Объекты

| Объект | Кратко в назначении |
|--------|---------------------|
| Apartamento № 56, Sosua Ocean Village (SOV) | `apt 56 SOV` |
| Laguna City Solar № 23 | `Solar 23 Laguna City` |

## Получатели (по типу инвойса)

| Тип | Объект | Получатель | Счёт RD (cuenta corriente, BHD León) |
|-----|--------|------------|--------------------------------------|
| Mantenimiento | apt 56 SOV | `Tenedora 98413,S.R.L.` | `21239920019` |
| Mantenimiento | Solar 23 Laguna City | `Impar,S.R.L.` | `08510260016` |
| Electricidad y agua | apt 56 SOV | `Impar,S.R.L.` | `08510260016` |
| Deuda principal + Interés (ипотека) | Solar 23 Laguna City | `Empresas Calurus S.R.L.` | `27521680029` |

Счета брать из блока **«Los pagos … en RD»** / **cuenta corriente** на инвойсе (не USD / cuenta ahorros). Банк получателя — **BHD León**; плательщик — **Banco Santa Cruz**.

Суммы в DOP брать из строки `… DOP` на инвойсе (не из USD). Курс указан на фактуре (`Tasa de cambio`).

## Формат блока для копипаста (Banco Santa Cruz)

Три строки на один инвойс, между инвойсами — пустая строка (два перевода строки):

```
<Получатель> (<счёт RD>)
<Назначение платежа>
<Сумма DOP>
```

### Обязательные правила

1. **Счёт RD в скобках за именем получателя** — всегда, в первой строке блока. Пример: `Tenedora 98413,S.R.L. (21239920019)`. Без скобок и без счёта — не отдавать.
2. Счёт — **только цифры**, без тире и пробелов (с инвойса `2123992-001-9` → пишем `21239920019`). Берём **cuenta corriente в DOP (RD)**; не подставлять USD-счета.
3. Сумма:
   - разделитель дробной части — **точка** (не запятая);
   - без разделителя тысяч: `72627.17`, не `72,627.17` и не `72 627.17`;
   - целые без `.00`: `24102`, не `24102.00`.
4. В конце материалов к оплате — **итого DOP** по всем счетам месяца.

## Шаблоны назначения платежа

Месяц и номер инвойса — из PDF. Для электричества/воды в назначении — **месяц периода потребления** (по датам на инвойсе), не месяц даты фактуры.

```
Mantenimiento <Mes> <Año> apt 56 SOV Invoice <номер>

Mantenimiento <Mes> <Año> Solar 23 Laguna City Invoice <номер>

Pago por deuda principal y Interes Solar 23 Laguna City Invoice <короткий номер> en <Mes> <Año>

Electricidad y agua apt 56 SOV en <Mes потребления> invoice <номер>
```

Для ипотеки (`SOSUA … / LGC Solar 23`) короткий номер — без ведущих нулей из `№ 0000-000073` → `73`.

Типичный порядок блоков (как в мобильном банке): mantenimiento apt 56 → mantenimiento Solar 23 → deuda/interés Solar 23 → electricidad/agua apt 56.

## Эталон: octubre 2026

Источник: Invoice № 122041, 122515, 0000-000091, 122704 (дата фактур 01/10/2026).  
Архив: `Accounting/доминикана-инвойсы/202610/`

```
Tenedora 98413,S.R.L. (21239920019)
Mantenimiento Octubre 2026 apt 56 SOV Invoice 122041
24514

Impar,S.R.L. (08510260016)
Mantenimiento Octubre 2026 Solar 23 Laguna City Invoice 122515
21836.50

Empresas Calurus S.R.L. (27521680029)
Pago por deuda principal y Interes Solar 23 Laguna City Invoice 91 en Octubre 2026
73868.66

Impar,S.R.L. (08510260016)
Electricidad y agua apt 56 SOV en Septiembre invoice 122704
39209.91
```

| Invoice | Содержание | DOP |
|---------|------------|-----|
| 122041 | Mantenimiento Octubre, apt 56 | 24 514,00 |
| 122515 | Mantenimiento Octubre, Solar 23 | 21 836,50 |
| 000091 | Deuda principal + Interés, Solar 23 | 73 868,66 |
| 122704 | Electricidad/agua, период 27.08–28.09 | 39 209,91 |

**Итого: 159 429,07 DOP**

## Эталон: septiembre 2026

Источник: Invoice № 120593, 121060, 0000-000083, 121249 (дата фактур 01/09/2026).  
Архив: `Accounting/доминикана-инвойсы/202609/`

```
Tenedora 98413,S.R.L. (21239920019)
Mantenimiento Septiembre 2026 apt 56 SOV Invoice 120593
24102

Impar,S.R.L. (08510260016)
Mantenimiento Septiembre 2026 Solar 23 Laguna City Invoice 121060
21469.50

Empresas Calurus S.R.L. (27521680029)
Pago por deuda principal y Interes Solar 23 Laguna City Invoice 83 en Septiembre 2026
72627.17

Impar,S.R.L. (08510260016)
Electricidad y agua apt 56 SOV en Agosto invoice 121249
41630.94
```

| Invoice | Содержание | DOP |
|---------|------------|-----|
| 120593 | Mantenimiento Septiembre, apt 56 | 24 102,00 |
| 121060 | Mantenimiento Septiembre, Solar 23 | 21 469,50 |
| 000083 | Deuda principal + Interés, Solar 23 | 72 627,17 |
| 121249 | Electricidad/agua, период 28.07–27.08 | 41 630,94 |

**Итого: 159 829,61 DOP**

## Эталон: agosto 2026

Источник: Invoice № 119003, 119449, 0000-000073, 119640 (дата фактур 01/08/2026).

```
Tenedora 98413,S.R.L. (21239920019)
Mantenimiento Agosto 2026 apt 56 SOV Invoice 119003
24102

Impar,S.R.L. (08510260016)
Mantenimiento Agosto 2026 Solar 23 Laguna City Invoice 119449
21469.50

Empresas Calurus S.R.L. (27521680029)
Pago por deuda principal y Interes Solar 23 Laguna City Invoice 73 en Agosto 2026
72627.17

Impar,S.R.L. (08510260016)
Electricidad y agua apt 56 SOV en Julio invoice 119640
56281.10
```

| Invoice | Содержание | DOP |
|---------|------------|-----|
| 119003 | Mantenimiento Agosto, apt 56 | 24 102,00 |
| 119449 | Mantenimiento Agosto, Solar 23 | 21 469,50 |
| 000073 | Deuda principal + Interés, Solar 23 | 72 627,17 |
| 119640 | Electricidad/agua, период 26.06–28.07 | 56 281,10 |
