---
title: Синтаксический контроль модулей 1С из CLI (Ubuntu VM)
tags:
- конфигуратор-cli
- ubuntu-vm
visibility: private
---

# Синтаксический контроль модулей 1С из CLI (Ubuntu VM)

## Описание

Запуск `DESIGNER /CheckModules` на Ubuntu VM по SSH с Mac: проверка модулей для тонкого клиента и сервера, лог в файл, код возврата. Логин/пароль ИБ подставлять локально.

**Когда применять:** Проверить конфигурацию/расширение на ошибки компиляции после загрузки правок.

**Ключевые слова:** CheckModules, синтаксический контроль, конфигуратор, DESIGNER, 1cv8, Ubuntu VM, ssh

**Источник:** `global/docs/1c-sintaksicheskiy-kontrol-cli-ubuntu-vm.md` — «Пример вручную (Ubuntu VM, SSH с Mac)»

## Код

```bash
ssh ubuntu 'set -euo pipefail
export DISPLAY=:0 LANG=ru_RU.UTF-8
CV8=/opt/1cv8/arm64/8.3.27.2074/1cv8
CONN="/S\"ubuntu:1541/hhhrm_dubai_karasev\""
LOG=/tmp/check_modules_hhhrm_dubai_karasev.log
USER1C="<администратор_ИБ>"
PASS1C="<пароль_1С>"

$CV8 DESIGNER $CONN /N"$USER1C" /P"$PASS1C" \
  /DisableStartupMessages /DisableStartupDialogs \
  /CheckModules -ThinClient -Server \
  /Out "$LOG"

RC=$?
echo CheckModules exit=$RC
tail -40 "$LOG"
exit $RC'
```
