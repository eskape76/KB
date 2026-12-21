---
title: 'Чтение xlsx без openpyxl: sharedStrings через zipfile'
visibility: private
---

# Чтение xlsx без openpyxl: sharedStrings через zipfile

## Описание

Чтение строк xlsx стандартной библиотекой Python: xlsx — zip-архив, общие строки лежат в `xl/sharedStrings.xml`. Доступ к именам внутри архива регистронезависимый.

**Когда применять:** Быстро разобрать xlsx (выгрузки ИТС, реестры) без установки openpyxl.

**Ключевые слова:** xlsx, Excel, zipfile, sharedStrings, ElementTree, без openpyxl

**Источник:** `global/docs/its-podpiski-uvedomleniya-o-prodlenii.md` — «1. Откуда брать список завершающихся подписок»

## Код

```python
import zipfile, xml.etree.ElementTree as ET
z = zipfile.ZipFile(path)
names = {n.lower(): n for n in z.namelist()}          # регистронезависимый доступ
ns = '{http://schemas.openxmlformats.org/spreadsheetml/2006/main}'
shared = [''.join(t.text or '' for t in si.iter(ns+'t'))
          for si in ET.fromstring(z.read(names['xl/sharedstrings.xml']))]
```
