---
title: Выгрузка конфигурации ИБ в файлы XML (DumpConfigToFiles)
tags:
- конфигуратор-cli
- ubuntu-vm
- git
visibility: private
---

# Выгрузка конфигурации ИБ в файлы XML (DumpConfigToFiles)

## Описание

Полная выгрузка конфигурации ИБ в XML через `DESIGNER /DumpConfigToFiles` во временный каталог и замена содержимого целевого каталога git-репозитория (`rm` + `cp -a`).

**Когда применять:** Обновить XML-исходники конфигурации в репозитории из ИБ.

**Ключевые слова:** DumpConfigToFiles, выгрузка конфигурации, XML, исходники, git, конфигуратор, Ubuntu VM

**Источник:** `global/docs/vygruzka-konfiguracii-v-fayly-ubuntu-vm.md` — «Команда (пример для hhhrm_31_karasev → hrm_dev)»

## Код

```bash
ssh ubuntu 'set -euo pipefail
export DISPLAY=:0 LANG=ru_RU.UTF-8
CV8=/opt/1cv8/arm64/8.3.27.2074/1cv8
CONN="/S\"ubuntu:1541/hhhrm_31_karasev\""
STAGE=/tmp/hrm_dev_export_$(date +%Y%m%d)
TARGET="/media/psf/Documents/Cursor/ЗУПХХ/hrm_dev"
LOG=/tmp/hrm_dump_files.log
USER1C="<администратор_ИБ>"
PASS1C="<пароль_1С>"

rm -rf "$STAGE" && mkdir -p "$STAGE"

$CV8 DESIGNER $CONN /N"$USER1C" /P"$PASS1C" \
  /DisableStartupMessages /DisableStartupDialogs \
  /DumpConfigToFiles "$STAGE" /Out "$LOG"

find "$TARGET" -mindepth 1 -maxdepth 1 -exec rm -rf {} +
cp -a "$STAGE"/. "$TARGET"/
rm -rf "$STAGE"

du -sh "$TARGET"'
```
