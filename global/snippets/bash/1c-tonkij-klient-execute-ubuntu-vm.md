---
title: Запуск тонкого клиента 1С с /Execute (Client Bridge) на Ubuntu VM
tags:
- clientbridge
- ubuntu-vm
visibility: private
---

# Запуск тонкого клиента 1С с /Execute (Client Bridge) на Ubuntu VM

## Описание

Фоновый запуск `1cv8c ENTERPRISE /Execute<epf>` на Ubuntu VM по SSH: открыть ИБ и выполнить внешнюю обработку (Client Bridge или любую .epf). Пароль — локально, не в git. Сборка EPF Client Bridge — `build_epf.sh`.

**Когда применять:** Запустить Client Bridge или внешнюю обработку в клиентском сеансе на VM.

**Ключевые слова:** тонкий клиент, 1cv8c, Execute, epf, Client Bridge, nohup, DISPLAY, Ubuntu VM

**Источник:** `global/docs/1c-tonkiy-klient-cli-ubuntu-vm.md` — «Шаблон запуска (фон)»; `global/docs/connectorapi/client-bridge-zapusk-cli.md` — «Запуск Client Bridge (копипаст)»; `global/docs/connectorapi/client-bridge.md` — «Запуск»

## Код

### Любая .epf

```bash
ssh ubuntu 'set -e
EPF="/media/psf/Home/Documents/cursor/clientbridge/ClientBridge.epf"   # или любая .epf
BIN=/opt/1cv8/arm64/8.3.27.2074/1cv8c
LOG=/tmp/1cv8c_execute.log
IB_REF="v8_Debet51_ControlCenter"   # подставить нужную ИБ
USER_1C="Карасев Евгений Сергеевич"
PASS_1C="…"                         # локально, не в git

nohup env DISPLAY=:0 LANG=ru_RU.UTF-8 \
  "$BIN" ENTERPRISE \
  /S"localhost/${IB_REF}" \
  /N"${USER_1C}" \
  /P"${PASS_1C}" \
  /DisableStartupMessages \
  /Execute"${EPF}" \
  >"$LOG" 2>&1 &
echo "pid=$!"
sleep 3
pgrep -af 1cv8c | head -5
cat "$LOG" 2>/dev/null || true
'
```

### Client Bridge

```bash
ssh ubuntu 'set -e
EPF=/media/psf/Home/Documents/cursor/clientbridge/ClientBridge.epf
BIN=/opt/1cv8/arm64/8.3.27.2074/1cv8c
LOG=/tmp/clientbridge_launch.log
IB_REF="v8_Debet51_ControlCenter"
USER_1C="Карасев Евгений Сергеевич"
PASS_1C="…"

test -f "$EPF"
nohup env DISPLAY=:0 LANG=ru_RU.UTF-8 \
  "$BIN" ENTERPRISE \
  /S"localhost/${IB_REF}" \
  /N"${USER_1C}" \
  /P"${PASS_1C}" \
  /DisableStartupMessages \
  /Execute"${EPF}" \
  >"$LOG" 2>&1 &
echo "pid=$! log=$LOG"
sleep 4
pgrep -af "1cv8c.*${IB_REF}|1cv8c ENTERPRISE" | head -5
'
```

### Сборка Client Bridge EPF

```bash
ssh ubuntu 'bash /media/psf/Home/Documents/cursor/clientbridge/build_epf.sh'
```
