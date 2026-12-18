# Client Bridge — исходники внешней обработки

Мост **connectorapi → клиент 1С** для Cursor. Работает **только в базах с расширением Коннектор**.

Фоновые задания стартуют через **`ООП.ФоновоеЗадание(Объект)`** — код модулей передаётся в JSON, без общих модулей в конфигурации базы.

## Версии

Маска: `1.0.<N>.<YYMMDD>` — см. `VERSION`, `CHANGELOG.md`.

В заголовке формы и в строке статуса отображается текущая версия (константа в `Форма/Module.bsl`, область `Версия`).

## Структура

```
clientbridge/
  ClientBridge/                 — EPF (форма + журнал)
  oop_modules/
    ClientBridge.bsl            — код модуля ожидания (в JSON → БиблиотекаКлассов.Модули.ClientBridge)
    ClientBridgeResult.bsl      — код модуля результата
  build_epf.sh
```

Скрипты Cursor: `v8_SelfStorage_Acc/scripts/code/clientbridge/`.

## ООП.ФоновоеЗадание — структура Объект

Стартер (`conf_connector/CommonModules/ООП`):

```bsl
МодульФоновогоЗадания = Объект.БиблиотекаКлассов.Модули.<ИмяМодуля>;
Выполнить(МодульФоновогоЗадания);
```

| Поле | Пример | Назначение |
|------|--------|------------|
| `МодульФоновогоЗадания` | `"ClientBridge"` | Имя ключа в `Модули` |
| `БиблиотекаКлассов.Модули.ClientBridge` | строка BSL | Тело модуля ожидания |
| `ТекстКомандJSON` | … | Payload для wait-модуля |
| `ИдЗадачи`, `ТекстРезультата` | … | Для result-модуля |

Старт:

```bsl
ФоновыеЗадания.Выполнить("ООП.ФоновоеЗадание", Параметры, ИдЗадачи, "ClientBridge");
```

## JSON запроса

```json
{
  "executeCode": "... connector_dispatch.bsl ...",
  "command": [ { "Контекст": "Сервер", "Код": "..." } ],
  "clientBridge": {
    "modules": {
      "ClientBridge": "... oop_module_wait ...",
      "ClientBridgeResult": "... oop_module_result ..."
    }
  }
}
```

Сборка JSON:

```bash
python3 scripts/prepare_clientbridge_json.py team/projects/client-bridge/examples/ping_server.json \
  | python3 scripts/connectorapi_1c.py --profile selfstorage_vm json /dev/stdin
```

## EPF

1. Собрать `ClientBridge.epf` (`build_epf.sh` на Ubuntu с DISPLAY/xvfb).
2. Открыть вручную в базе с Коннектором.

EPF для result-ФЗ использует тот же код, что `oop_modules/ClientBridgeResult.bsl` (функция `КодМодуляРезультатаООП` в форме).

## Сборка EPF

```bash
ssh ubuntu 'bash /media/psf/Home/Documents/cursor/clientbridge/build_epf.sh'
```

На VM нужен `DISPLAY=:0` (скрипт выставляет сам). ClassId в `ClientBridge.xml`: `c3831ec8-d8d5-4f93-8a22-f9bfae07327f`.

## E2E без GUI

```bash
bash scripts/run_clientbridge_e2e.sh
```

С реальной EPF — открыть `ClientBridge.epf` вручную в базе с Коннектором.

Документация: [knowledgebase/docs/connectorapi/client-bridge.md](../../knowledgebase/docs/connectorapi/client-bridge.md).
