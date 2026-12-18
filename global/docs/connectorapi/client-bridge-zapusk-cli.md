# Client Bridge: запуск через CLI на Ubuntu VM

Как поднять **тонкий клиент с `ClientBridge.epf`**, чтобы Cursor мог слать клиентские шаги (`ОткрытьФорму`, чтение реквизитов формы и т.д.) через connectorapi.

Общее устройство моста: [client-bridge.md](./client-bridge.md).  
Общий CLI тонкого клиента и `/Execute`: [1c-tonkiy-klient-cli-ubuntu-vm.md](../1c-tonkiy-klient-cli-ubuntu-vm.md).

---

## Зачем отдельно

| Без этого | С этим |
|-----------|--------|
| HTTP `executeCode` только на сервере | Клиентские `command[]` с `Контекст: Клиент` |
| Ответ `busy` / зависание wait-ФЗ | EPF опрашивает ФЗ раз в 1 с и выполняет шаги |

Ручной вариант с Mac (`open ~/Documents/cursor/clientbridge/ClientBridge.epf`) тоже работает, если база уже открыта в тонком клиенте. Для агента на VM надёжнее **один** CLI-запуск `1cv8c … /Execute`.

---

## Предусловия

1. На ИБ установлено расширение **Коннектор** (HTTP `/hs/connectorapi/execquery`).
2. Собран `ClientBridge.epf`:
   ```bash
   ssh ubuntu 'bash /media/psf/Home/Documents/cursor/clientbridge/build_epf.sh'
   ```
   Путь на VM: `/media/psf/Home/Documents/cursor/clientbridge/ClientBridge.epf`  
   (на Mac то же через Parallels Home).
3. Известны `/S`, `/N`, `/P` целевой базы ([тонкий клиент CLI](../1c-tonkiy-klient-cli-ubuntu-vm.md)).

---

## Запуск Client Bridge (копипаст)

Подставить `IB_REF`, пользователя и пароль **локально** (из `ibases.v8i` / `default.*.vrd`, не в git):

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

Проверка сеанса: в `rac session list` для этой ИБ есть `app-id = 1CV8C`.

На форме обработки: журнал команд, в заголовке версия `1.0.N.YYMMDD`. Один экземпляр на базу — не открывать вторую копию без нужды.

---

## Отправка команды с Mac (после старта)

Профиль / URL — под целевую публикацию ([connectorapi-endpoints.md](../connectorapi-endpoints.md)).

```bash
cd ~/Documents/Cursor/v8_SelfStorage_Acc

# ping (только серверный шаг — проверка dispatch)
python3 scripts/prepare_clientbridge_json.py \
  team/projects/client-bridge/examples/ping_server.json \
| env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
    CONNECTOR_BASE="http://10.211.55.4/<публикация>/hs/connectorapi/execquery" \
    CONNECTOR_TOKEN="cursor" \
  python3 scripts/connectorapi_1c.py --timeout 30 json /dev/stdin
```

Клиентский шаг (пример — открыть форму): JSON с `"Контекст": "Клиент"` и `ОткрытьФорму(...)` / `ПолучитьФорму(...).Открыть()`.  
Каталог действий: [client-bridge-actions.md](./client-bridge-actions.md).

`Переменные` из клиентского шага в HTTP `response` по умолчанию **не** возвращаются — для QA часто кодируют итог в текст исключения `QA_DATA:…` (шаг `Успех=false`, данные в `Ошибка`).

---

## Типичные ответы

| Ответ | Смысл |
|-------|--------|
| `response.error = "busy"` | Уже есть активный wait-ФЗ `ClientBridge` **или** EPF не забрала прошлую задачу. Подождать / не слать второй wait подряд; убедиться, что форма EPF открыта |
| Таймаут HTTP 25–90 с | Нет `1CV8C` или EPF не запущена — повторить `/Execute` |
| `Успех: true`, шаги с `Контекст: Клиент` | Мост жив |
| `Interactive operation not enabled` в `executeCode` без моста | Ожидаемо: `ПолучитьФорму` на HTTP-сервере нельзя — только через Client Bridge |

Не завершать чужие сеансы `rac session terminate` без явного согласия владельца.

---

## Связь с ручным `open` на Mac

```bash
open ~/Documents/cursor/clientbridge/ClientBridge.epf
```

Откроет EPF в контексте **уже выбранной / последней** базы стартера Mac. Для серверных ИБ на `ubuntu:1541` удобнее CLI на самой VM (сеанс `1CV8C` с `host=ubuntu`, `client-ip=127.0.0.1`) — так делал QA WAVE3 A.1.

---

## Связанные файлы

- `~/Documents/cursor/clientbridge/ClientBridge.epf` — артефакт
- `~/Documents/cursor/clientbridge/build_epf.sh` — сборка
- `v8_SelfStorage_Acc/scripts/prepare_clientbridge_json.py`
- `v8_SelfStorage_Acc/scripts/connectorapi_1c.py`

*Практика: WAVE3 пакет A.1 (`v8_Debet51_ControlCenter`), 2026-09-18.*
