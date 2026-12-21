---
title: Частичная загрузка конфигурации из XML в ИБ (LoadConfigFromFiles -partial)
tags:
- конфигуратор-cli
- ubuntu-vm
visibility: private
---

# Частичная загрузка конфигурации из XML в ИБ (LoadConfigFromFiles -partial)

## Описание

Загрузка отдельных объектов конфигурации (пример — общий модуль) из XML-выгрузки в ИБ: список файлов в `-listfile`, `-partial -updateConfigDumpInfo`. После загрузки нужно обновить конфигурацию БД.

**Когда применять:** Залить в ИБ изменённые модули без полной загрузки конфигурации.

**Ключевые слова:** LoadConfigFromFiles, partial, listfile, частичная загрузка, XML, конфигуратор, Ubuntu VM

**Источник:** `global/docs/chastichnaya-zagruzka-vygruzka-konfiguracii-ubuntu-vm.md` — «Пример: один общий модуль»

## Код

```bash
ssh ubuntu 'set -euo pipefail
export DISPLAY=:0 LANG=ru_RU.UTF-8
CV8=/opt/1cv8/arm64/8.3.27.2074/1cv8
CONN="/S\"ubuntu:1541/hhhrm_31_karasev\""
CFG="/media/psf/Documents/Cursor/ЗУПХХ/hrm_dev"   # или hrm_dubai, hrm_coz, ...
LIST=/tmp/partial_load_list.txt
LOG=/tmp/partial_load.log
USER1C="<администратор_ИБ>"
PASS1C="<пароль_1С>"

cat > "$LIST" <<EOF
CommonModules/ххИнтеграцияEDP.xml
CommonModules/ххИнтеграцияEDP/Ext/Module.bsl
EOF

$CV8 DESIGNER $CONN /N"$USER1C" /P"$PASS1C" \
  /DisableStartupMessages /DisableStartupDialogs \
  /LoadConfigFromFiles "$CFG" \
  -listfile "$LIST" \
  -Format Hierarchical \
  -partial \
  -updateConfigDumpInfo \
  /Out "$LOG"

echo exit=$?
tail -20 "$LOG"'
```
