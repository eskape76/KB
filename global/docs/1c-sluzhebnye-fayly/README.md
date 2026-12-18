# 1С: служебные файлы (Приложение 3)

Официальное описание форматов служебных файлов «1С:Предприятия» — **Приложение 3** к *Руководству администратора* (выгрузка с ИТС).

## Файл в базе знаний

| Файл | Назначение |
|------|------------|
| [prilozhenie-3-sluzhebnye-fayly.html](./prilozhenie-3-sluzhebnye-fayly.html) | Полный HTML-документ (разделы 3.1–3.28) |

Исходник на диске пользователя: `~/Downloads/3.27 Файл объектов.html` (имя файла в загрузках — по разделу 3.27; внутри — всё приложение 3).

Канонический URL ИТС: https://its.1c.ru/db/content/v839doc/src/руководство%20администратора/приложение%203.%20описание%20и%20расположение%20служебных%20файлов.htm

Кодировка HTML: Windows-1251. Дата изменения в метаданных ИТС: 2017-04-25.

## Как пользоваться агенту

Перед ответами про формат, расположение или атрибуты служебных файлов 1С — **читать этот HTML** (grep / Read по имени файла или якорю `name="issogl1_3.N_..."`), не выдумывать структуру XML/ini/cfg.

Для быстрого поиска раздела в репозитории:

```bash
rg -n 'default\.vrd|logcfg\.xml|ibases\.v8i' knowledgebase/docs/1c-sluzhebnye-fayly/prilozhenie-3-sluzhebnye-fayly.html
```

Якоря разделов в HTML: `name="issogl1_3.N_..."` (например `issogl1_3.16_default.vrd`, `issogl1_3.27_файл_списка_объектов`).

## Оглавление разделов

| § | Файл / тема | Якорь (фрагмент) |
|---|-------------|------------------|
| 3.1 | `*.1ccr` | `issogl1_3.1__1ccr` |
| 3.2 | `*.mft` | `issogl1_3.2__mft` |
| 3.3 | `*.v8i` | `issogl1_3.3__v8i` |
| 3.4 | `1cescmn.cfg` | `issogl1_3.4_1cescmn.cfg` |
| 3.5 | `1cestart.cfg` | `issogl1_3.5_1cestart.cfg` |
| 3.6 | `1CV8Clst.lst` | `issogl1_3.6_1cv8clst.lst` |
| 3.7 | `1cv8conn.pfl` | `issogl1_3.7_1cv8conn.pfl` |
| 3.8 | `1cv8wsrv.lst` | `issogl1_3.8_1cv8wsrv.lst` |
| 3.9 | `adminstall.cfg` | `issogl1_3.9_adminstall.cfg` |
| 3.10 | `appsrvrs.lst` | `issogl1_3.10_appsrvrs.lst` |
| 3.11 | `cfgrepo.conf` | `issogl1_3.11_cfgrepo.conf` |
| 3.12 | `comcntrcfg.xml` | `issogl1_3.12_comcntrcfg.xml` |
| 3.13 | `conf.cfg` | `issogl1_3.13_conf.cfg` |
| 3.14 | `debugcfg.xml` | `issogl1_3.14_debugcfg.xml` |
| 3.15 | `def.usr` | `issogl1_3.15_def.usr` |
| 3.16 | `default.vrd` | `issogl1_3.16_default.vrd` |
| 3.17 | `inetcfg.xml` | `issogl1_3.17_inetcfg.xml` |
| 3.18 | `location.cfg` | `issogl1_3.18_location.cfg` |
| 3.19 | `logcfg.xml` | `issogl1_3.19_logcfg.xml` |
| 3.20 | `logui.txt` | `issogl1_3.20_logui.txt` |
| 3.21 | `nethasp.ini` | `issogl1_3.21_nethasp.ini` |
| 3.22 | `nhsrv.ini` | `issogl1_3.22_nhsrv.ini` |
| 3.23 | `ring-commands.cfg` | `issogl1_3.23_ring-commands.cfg` |
| 3.24 | `srv1cv83` | `issogl1_3.24_srv1cv83` |
| 3.25 | `swpuser.ini` | `issogl1_3.25_swpuser.ini` |
| 3.26 | `testcfg.xml` | `issogl1_3.26_testcfg.xml` |
| 3.27 | Файл списка объектов (`Objects`, хранилище, сравнение) | `issogl1_3.27_файл_списка_объектов` |
| 3.28 | Файл настроек объединения | `issogl1_3.28_файл_настроек_объединения` |

## Связанные runbook'и

- HTTP-публикация, `default.vrd`: [publikaciya-ib-ubuntu-apache.md](../publikaciya-ib-ubuntu-apache.md) (практика на VM) + §3.16 в HTML выше (официальная схема).
- Реестр ИБ `ibases.v8i`: [lokalnaya-virtualka.md](../lokalnaya-virtualka.md) + §3.3 в HTML.
- Хранилище `cfgrepo.conf`: §3.11 в HTML.

## Роль admin

Роль системного администратора Экипажа ссылается на этот справочник в `team/crew/admin/PROMPT.md`.
