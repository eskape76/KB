---
title: 'DGII (Доминикана): поиск RNC программно'
visibility: private
---

# DGII (Доминикана): поиск RNC программно

## Описание

Запрос к форме DGII ConsultasWeb (ASP.NET): получить `__VIEWSTATE` / `__EVENTVALIDATION`, отправить асинхронный POST с RNC/Cédula и разобрать таблицу ответа в словарь полей.

**Когда применять:** Проверка RNC контрагента в Доминикане (JuntoYa, Odoo).

**Ключевые слова:** DGII, RNC, cédula, ASP.NET, VIEWSTATE, Доминикана, JuntoYa

**Источник:** `projects/JuntoYa/dgii-rnc-knowledge-base.md` — «Шаблон (Python)»

## Код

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
