# JuntoYa — DGII RNC. База знаний

> Собрано в ходе исследования официальных источников DGII. Дата: 2026-07-09.

## 1. Что такое RNC

**RNC** (Registro Nacional de Contribuyentes) — уникальный постоянный налоговый идентификатор в Доминиканской Республике. Ведёт **DGII** (Dirección General de Impuestos Internos, Impuestos Internos).

| Тип | Формат номера | Пример |
|---|---|---|
| Persona jurídica (юрлицо) | 9 цифр | `131636357` → отображается как `131-63635-7` |
| Persona física (физлицо) | 11 цифр (= cédula) | `00112345678` |

Два типа записей в реестре:

- **Contribuyentes** — ведут экономическую деятельность, периодические налоговые обязательства.
- **Registrados** — зарегистрированы для разовых операций (владелец авто/недвижимости, наёмный работник, дипломат и т.п.).

---

## 2. Официальный веб-сервис поиска

### Consulta RNC (публичная, бесплатная, без логина)

| Параметр | Значение |
|---|---|
| URL | https://dgii.gov.do/app/WebApps/ConsultasWeb2/ConsultasWeb/consultas/rnc.aspx |
| Орган | DGII |
| Поиск по | RNC/cédula **или** nombre/razón social (мин. 4 символа) |
| Captcha | **нет** (на 2026-07-09) |
| Логин | не требуется |

Альтернативный путь в меню сайта: **Herramientas → Consultas → RNC Contribuyentes / RNC Registrados**.

### Поля в результате веб-поиска

| Поле (ES) | Описание |
|---|---|
| Cédula/RNC | Номер (с дефисами: `131-63635-7`) |
| Nombre/Razón Social | Юридическое наименование |
| Nombre Comercial | Торговое наименование |
| Categoría | Категория налогоплательщика |
| Régimen de pagos | Режим (напр. `NORMAL`) |
| Estado | `ACTIVO`, `SUSPENDIDO`, `INACTIVO` |
| Actividad Económica | Код/описание по CIIU |
| Administración Local | Локальная налоговая администрация |
| Facturador Electrónico | `SI` / `NO` — электронное выставление счетов |
| Licencias de Comercialización de VHM | Лицензии на торговлю алкоголем/табаком |

### Значения Estado

| Estado | Смысл | Можно выставлять NCF? |
|---|---|---|
| ACTIVO | Обязательства в порядке | Да |
| SUSPENDIDO | Есть задолженности перед DGII | Да, но кредит фискальный может быть отклонён |
| INACTIVO | Снят с учёта / не существует | Нет |

---

## 3. Массовая выгрузка (офлайн-поиск)

С той же страницы Consulta RNC доступны ссылки на полный реестр:

| Формат | URL | Примечание |
|---|---|---|
| TXT (ZIP) | https://dgii.gov.do/app/WebApps/Consultas/RNC/DGII_RNC.zip | ~86 МБ, обновляется ежедневно (~02:00) |
| CSV (ZIP) | https://dgii.gov.do/app/WebApps/Consultas/RNC/RNC_CONTRIBUYENTES.zip | Может отдавать 403 без браузерного referer |

Файл внутри ZIP: `TMP/DGII_RNC.TXT`, разделитель полей — `|`, кодировка Latin-1/Windows-1252.

### Структура DGII_RNC.TXT

```
RNC|RazonSocial|NombreComercial|ActividadEconomica|...|...|...|...|Fecha|Estado|Regimen
```

Пример строки (актividad в TXT обрезана):

```
131636357|CONSTRUCTORA DOMCONST SRL|CONSTRUCTORA DOMCONST|SERVICIOS INMOBILIARIOS REALIZ| | | | |29/06/2017|ACTIVO|NORMAL
```

Поля 5–8 в TXT часто пустые; полный текст активности — только через веб-поиск.

---

## 4. Программный поиск (ASP.NET POST)

Страница — ASP.NET WebForms с UpdatePanel. Поиск работает через POST без captcha.

### Алгоритм

1. `GET` страницы → извлечь `__VIEWSTATE`, `__VIEWSTATEGENERATOR`, `__EVENTVALIDATION`.
2. `POST` с заголовком `X-Requested-With: XMLHttpRequest` и полями формы.
3. Разобрать ответ (формат ASP.NET AJAX: `1|#||4|...|updatePanel|...` + HTML таблица результатов).

### Ключевые поля POST

```
ctl00$cphMain$txtRNCCedula = 131636357
ctl00$cphMain$hidActiveTab = rnc
ctl00$cphMain$btnBuscarPorRNC = BUSCAR
ctl00$smMain = ctl00$upMainMaster|ctl00$cphMain$upBusqueda
__ASYNCPOST = true
```

### Поиск по имени

```
ctl00$cphMain$txtRazonSocial = DOMCONST   # мин. 4 символа
ctl00$cphMain$btnBuscarPorRazonSocial = BUSCAR
ctl00$cphMain$hidActiveTab = razonsocial
```

### Шаблон (Python)

```python
import re, urllib.request, urllib.parse, http.cookiejar

RNC_URL = "https://dgii.gov.do/app/WebApps/ConsultasWeb2/ConsultasWeb/consultas/rnc.aspx"

def lookup_rnc(rnc: str) -> dict:
    cj = http.cookiejar.CookieJar()
    opener = urllib.request.build_opener(urllib.request.HTTPCookieProcessor(cj))
    opener.addheaders = [("User-Agent", "Mozilla/5.0")]

    html = opener.open(RNC_URL, timeout=60).read().decode("utf-8", errors="replace")
    vs  = re.search(r'id="__VIEWSTATE" value="([^"]+)"', html).group(1)
    vsg = re.search(r'id="__VIEWSTATEGENERATOR" value="([^"]+)"', html).group(1)
    ev  = re.search(r'id="__EVENTVALIDATION" value="([^"]+)"', html).group(1)

    payload = {
        "ctl00$smMain": "ctl00$upMainMaster|ctl00$cphMain$upBusqueda",
        "__EVENTTARGET": "", "__EVENTARGUMENT": "",
        "__VIEWSTATE": vs, "__VIEWSTATEGENERATOR": vsg, "__EVENTVALIDATION": ev,
        "ctl00$cphMain$txtRNCCedula": rnc.replace("-", ""),
        "ctl00$cphMain$hidActiveTab": "rnc",
        "__ASYNCPOST": "true",
        "ctl00$cphMain$btnBuscarPorRNC": "BUSCAR",
    }
    data = urllib.parse.urlencode(payload).encode()
    req = urllib.request.Request(RNC_URL, data=data, headers={
        "Content-Type": "application/x-www-form-urlencoded; charset=UTF-8",
        "X-Requested-With": "XMLHttpRequest",
    })
    resp = opener.open(req, timeout=60).read().decode("utf-8", errors="replace")

    fields = {}
    for label, value in re.findall(
        r"<td[^>]*font-weight:bold[^>]*>([^<]+)</td><td>([^<]*)</td>", resp
    ):
        key = re.sub(r"&#(\d+);", lambda m: chr(int(m.group(1))), label).strip()
        val = re.sub(r"&#(\d+);", lambda m: chr(int(m.group(1))), value).strip()
        fields[key] = val
    return fields
```

### Офлайн-поиск по TXT

```bash
curl -sSL -o /tmp/DGII_RNC.zip \
  "https://dgii.gov.do/app/WebApps/Consultas/RNC/DGII_RNC.zip"
unzip -p /tmp/DGII_RNC.zip TMP/DGII_RNC.TXT | rg "^131636357\\|"
```

---

## 5. Справочная запись: RNC 131636357

Данные получены из официального Consulta RNC DGII, 2026-07-09.

| Поле | Значение |
|---|---|
| RNC | `131636357` (`131-63635-7`) |
| Razón Social | **CONSTRUCTORA DOMCONST SRL** |
| Nombre Comercial | CONSTRUCTORA DOMCONST |
| Categoría | *(пусто)* |
| Régimen de pagos | NORMAL |
| Estado | **ACTIVO** |
| Fecha de inscripción | 29/06/2017 |
| Actividad Económica | SERVICIOS INMOBILIARIOS REALIZADOS A CAMBIO DE UNA RETRIB. O POR CONTRATA (INCL. COMPRA, VENTA, ALQUILER, REMATE, TASACIÓN, ADM DE |
| Administración Local | ADM LOCAL PUERTO PLATA |
| Facturador Electrónico | SI |
| Licencias VHM | N/A |

Публичный сайт компании: https://domconst.com — строительная и недвижимостная компания на севере ДР (Sosúa, Cabarete).

---

## 6. Связанные сервисы DGII

| Сервис | URL | Назначение |
|---|---|---|
| Oficina Virtual (OFV) | https://dgii.gov.do/ofv/ | Личный кабинет налогоплательщика (логин = RNC/cédula) |
| Registro al RNC | https://dgii.gov.do/cicloContribuyente/registroRNC/ | Информация о регистрации |
| Guía RNC (PDF) | https://dgii.gov.do/publicacionesOficiales/bibliotecaVirtual/contribuyentes/rnc/Documents/Guia%202%20-%20%28RNC%29.pdf | Официальное руководство |
| Paso a paso consulta (PDF) | https://dgii.gov.do/publicacionesOficiales/bibliotecaVirtual/contribuyentes/rnc/Documents/Paso%20a%20paso%20consulta%20RNC%20contribuyente.pdf | Инструкция по веб-поиску |

---

## 7. Практические заметки для JuntoYa

- Перед выставлением NCF (фискальных счетов) в Odoo **проверять Estado = ACTIVO** через Consulta RNC.
- RNC юрлица вводить **без дефисов** (`131636357`), DGII в ответе форматирует как `131-63635-7`.
- Для массовой валидации контрагентов — скачивать `DGII_RNC.zip` и строить локальный индекс.
- Веб-POST стабильно работает без captcha; при изменении разметки DGII парсер может потребовать обновления.
- CSV-архив (`RNC_CONTRIBUYENTES.zip`) с сервера может блокироваться (403); TXT-архив доступен стабильно.
