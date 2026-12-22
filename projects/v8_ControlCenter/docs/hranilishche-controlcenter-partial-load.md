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

## Версия конфигурации

Каждое помещение идёт с захватом корня, версия поднимается по маске (как у расширения «Коннектор», `projects/connector_extension/docs/hranilishche-i-versii-rasshireniya.md`):

```
1.0.<третье число из хранилища + 1>.<дата захвата ггММдд>
```

- Третье число брать из последней версии хранилища (`report <N>` → «Версия конфигурации»), не из `conf_main`.
- Четвёртое число — **дата захвата**, не копировать из прошлой версии или имени старой папки `repo-lock` (ошибка 2026-12-22: в хранилище ушла `1.0.58.260911`, исправлено версией хранилища 65 = `1.0.58.261221`).
- Папка материалов: `repo-lock/<полная версия>/`.

## Конвейер (проверено 2026-12-22, версия 1.0.58.261221, версии хранилища 64–65)

Скрипт: `v8_ControlCenter/repo-lock/<версия>/cc_designer.py` (запуск на VM: `ssh ubuntu 'cd /media/psf/Documents/Cursor/v8_ControlCenter/repo-lock/<версия> && python3 cc_designer.py <шаг>'`). Скрипт берёт файлы из своей папки. Шаги: `report [NBegin]` (txt в `/tmp/cc_repo_report.txt`) / `fullreport`, `lock` (с `-revised`), `dump`, `fulldump`, `load` (+ `UpdateDBCfg -Server`), `commit "<комментарий>"`, `unlock`. Переменные: `CC_OBJECTS` (по умолчанию `objects.xml`), `CC_LIST` (`listFile.txt`), `CC_STAGE` (`/tmp/cc_stage`).

1. Поднять `<Version>` в `conf_main/Configuration.xml` по маске выше; в `repo-lock/<версия>/` — `objects.xml` (корень `includeChildObjects=false` + объекты) и `listFile.txt` (пути файлов).
2. `lock` — захват с получением актуальных версий объектов из хранилища.
3. Проверка расхождений: `dump` захваченных объектов в `/tmp/cc_before` и `diff` с `conf_main` — в `.bsl` должны быть только свои правки.
4. Staging `/tmp/cc_stage`: **XML-описания брать из выгрузки ИБ** (`fulldump` → `/tmp/cc_full`, формат 2.21 платформы 8.5), из `conf_main` — только `.bsl`; в корне заменить версию. `conf_main` выгружен в формате 2.20 (8.3.27): его XML форм/объектов отличаются свойствами (`LockOwner`/`LockOwnerWindow`, `RowSelectionMode`, `*BWA` и т. п.) и могут затереть свойства при загрузке.
5. Если в listFile есть XML справочника — положить в staging и его `Forms/` из `/tmp/cc_full` (иначе «Файл объекта не существует»), загружаются только файлы из listFile.
6. `load` → `UpdateDBCfg -Server` → `commit`.

Только смена версии: `CC_OBJECTS=objects_version.xml` (один корень), `CC_LIST=listFile_version.txt` (`Configuration.xml`), `CC_STAGE=/tmp/cc_full` после `fulldump` и `sed` версии в корне.

Грабли: `listFile.txt`, записанный с Mac, может быть с CRLF — для 1С и bash отдавать копию с LF (скрипт делает `/tmp/cc_list.txt`). Синтаксический контроль — только по явному запросу владельца.

Выкладка в боевые КЦ — отдельно (кампания «Обновить конфигурацию из хранилища» или пакетно), см. протоколы задач обновления.
