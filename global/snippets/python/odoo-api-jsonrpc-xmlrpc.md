---
title: 'Odoo API: вызов через JSON-RPC и XML-RPC'
tags:
- odoo
visibility: private
---

# Odoo API: вызов через JSON-RPC и XML-RPC

## Описание

Шаблоны вызова Odoo 19 API: `execute_kw` через JSON-RPC (`/jsonrpc`, обработка `error`) и аутентификация через XML-RPC (`/xmlrpc/2/common`, `/xmlrpc/2/object`). Пароль — из переменной окружения / конфигурации, не в коде.

**Когда применять:** Чтение и запись моделей Odoo (JuntoYa) из скрипта.

**Ключевые слова:** Odoo, JSON-RPC, XML-RPC, execute_kw, search_read, authenticate, uid

**Источник:** `projects/JuntoYa/odoo-api-knowledge-base.md` — «Шаблон вызова (Python, JSON-RPC)», «Шаблон вызова (Python, XML-RPC)»

## Код

### JSON-RPC

```python
import json, os, urllib.request

URL = "https://erp.juntoya.com/jsonrpc"
DB  = "odoo19db"
UID = ...  # common.authenticate(...)
PWD = os.environ["ODOO_PASSWORD"]

def rpc(model, method, args=None, kw=None):
    body = {
        "jsonrpc": "2.0", "method": "call", "id": 1,
        "params": {
            "service": "object", "method": "execute_kw",
            "args": [DB, UID, PWD, model, method, args or [], kw or {}]
        }
    }
    req = urllib.request.Request(URL, data=json.dumps(body).encode(),
                                 headers={"Content-Type": "application/json"})
    resp = json.loads(urllib.request.urlopen(req).read())
    if "error" in resp:
        raise SystemExit(json.dumps(resp["error"], indent=2, ensure_ascii=False))
    return resp["result"]

# пример: пустой домен = []
rules = rpc("hr.salary.rule", "search_read",
            kw={"fields": ["name", "code"], "limit": 10})
```

### XML-RPC

```python
import os, xmlrpc.client

from odoo_config import ODOO_URL, ODOO_DB, ODOO_LOGIN, ODOO_PASSWORD

common = xmlrpc.client.ServerProxy(f"{ODOO_URL}/xmlrpc/2/common")
uid    = common.authenticate(ODOO_DB, ODOO_LOGIN, ODOO_PASSWORD, {})
models = xmlrpc.client.ServerProxy(f"{ODOO_URL}/xmlrpc/2/object")
```
