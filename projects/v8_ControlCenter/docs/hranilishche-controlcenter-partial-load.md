---
title: 'ControlCenter: хранилище, partial load и помещение с VM (8.5.1)'
tags:
- control-center
- конфигуратор-cli
- ubuntu-vm
- 1с
visibility: private
---

# ControlCenter: хранилище, partial load и помещение с VM (8.5.1)

## Адреса

| Параметр | Значение |
|----------|----------|
| Хранилище | `http://repository.profaliance.ru/8.5.1.1302/conf.1ccr/v8_ControlCenter` (путь `8.3.27.2074` больше не использовать) |
| Пользователь хранилища | `icpm-vm-esk02@v8_ControlCenter`, пароль пустой (не передавать `/ConfigurationRepositoryP`) |
| ИБ на VM | `/S localhost:1541/v8_ControlCenter`, кластер 8.5.1.1302 |
| Пользователь ИБ | `Карасев Евгений Сергеевич`, пароль пустой, ключ `/WA-` |
| Клиент | `/opt/1cv8/arm64/8.5.1.1302/1cv8 DESIGNER`, `DISPLAY=:0` |

## Конвейер (проверено 2026-12-22, версия 1.0.58.260911, версия хранилища 64)

Скрипт: `v8_ControlCenter/repo-lock/<версия>/cc_designer.py` (запуск на VM: `ssh ubuntu 'cd /media/psf/Documents/Cursor/v8_ControlCenter/repo-lock/<версия> && python3 cc_designer.py <шаг>'`). Шаги: `report` / `fullreport`, `lock` (с `-revised`), `dump`, `fulldump`, `load` (+ `UpdateDBCfg -Server`), `commit "<комментарий>"`, `unlock`.

1. Поднять `<Version>` в `conf_main/Configuration.xml`; в `repo-lock/<версия>/` — `objects.xml` (корень `includeChildObjects=false` + объекты) и `listFile.txt` (пути файлов).
2. `lock` — захват с получением актуальных версий объектов из хранилища.
3. Проверка расхождений: `dump` захваченных объектов в `/tmp/cc_before` и `diff` с `conf_main` — в `.bsl` должны быть только свои правки.
4. Staging `/tmp/cc_stage`: **XML-описания брать из выгрузки ИБ** (`fulldump` → `/tmp/cc_full`, формат 2.21 платформы 8.5), из `conf_main` — только `.bsl`; в корне заменить версию. `conf_main` выгружен в формате 2.20 (8.3.27): его XML форм/объектов отличаются свойствами (`LockOwner`/`LockOwnerWindow`, `RowSelectionMode`, `*BWA` и т. п.) и могут затереть свойства при загрузке.
5. Если в listFile есть XML справочника — положить в staging и его `Forms/` из `/tmp/cc_full` (иначе «Файл объекта не существует»), загружаются только файлы из listFile.
6. `load` → `UpdateDBCfg -Server` → `commit`.

Грабли: `listFile.txt`, записанный с Mac, может быть с CRLF — для 1С и bash отдавать копию с LF (скрипт делает `/tmp/cc_list.txt`). Синтаксический контроль — только по явному запросу владельца.

Выкладка в боевые КЦ — отдельно (кампания «Обновить конфигурацию из хранилища» или пакетно), см. протоколы задач обновления.
