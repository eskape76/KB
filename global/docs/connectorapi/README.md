# connectorapi — коллекция примеров

| Пример | Файл | Описание |
|--------|------|----------|
| **BSL-приёмы, многострочные строки** | [bsl-patterns.md](./bsl-patterns.md) | `\|` в литералах, поиск документов, каркас executeCode |
| **Правило Коннектора: фрагменты executeCode** | [pravilo-executeCode-fragmenty.md](./pravilo-executeCode-fragmenty.md) | Приёмник без InjectionPort: склейка `&`, лимит 1000 символов |
| **Приёмник InjectionPort + EPF** | [priemnik-injectionPort-executeBody.md](./priemnik-injectionPort-executeBody.md) | Канон InvoiceSync: `body` + контракт, тонкий адаптер Коннектора, отладка формой |
| execquery / CSV | [../connectorapi-execquery.md](../connectorapi-execquery.md) | `query`, `executeCode`; **ЗУП HH: `КоннекторCore`, CSV через `S.HTTPСервисОтвет`** |
| Endpoints | [../connectorapi-endpoints.md](../connectorapi-endpoints.md) | URL office + SelfStorage PROD (`darkwing_prod`) + VM |
| **Client Bridge** | [client-bridge.md](./client-bridge.md) | HTTP → клиент 1С через ФЗ + EPF |
| **Сборка ClientBridge.epf** | [client-bridge.md § build_epf.sh](./client-bridge.md#сборка-epf-build_epfsh) | `~/Documents/cursor/clientbridge/build_epf.sh` на Ubuntu VM |
| **Client Bridge — действия** | [client-bridge-actions.md](./client-bridge-actions.md) | Каталог паттернов `command[]` (найти + открыть форму, …) |
| jsonDocument | `v8_SelfStorage_Acc/scripts/code/clientbridge/json_document_test.bsl` | Произвольный JSON в теле POST |

Скрипт: `v8_SelfStorage_Acc/scripts/connectorapi_1c.py` (`query`, `code`, `code-file`, `json`, `json-file`).
