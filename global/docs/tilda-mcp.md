# Тильда MCP — доступ для агента Cursor (сайт Профальянс)

Канон подключения официального MCP Тильды к Cursor для правок [profaliance.ru](https://profaliance.ru).

Связанный Cursor-проект: [profaliance-site](file:///Users/eskape/Documents/Cursor/profaliance-site/).  
Журнал доработок виджета релизов: [2026-12-11_web-releases-tilda.md](file:///Users/eskape/Documents/Cursor/profaliance-site/docs/2026-12-11_web-releases-tilda.md).

## Что это

MCP-сервер Тильды (бета): агент правит проекты через инструменты (`get_projects`, `get_pages`, `add_record`, `update_record`, `publish_page`, `add_new_project`, …), а не через «подключение MCP на публичную страницу».

Нужен тариф **Personal или Business**.

## Endpoint

| | |
|---|---|
| URL | `https://tilda.ru/api/mcp/` (косая в конце обязательна) |
| Транспорт | Streamable HTTP |
| Auth | заголовок `Authorization: Bearer <ключ>` |

## Конфиг Cursor

Файл: `~/.cursor/mcp.json`

```json
{
  "mcpServers": {
    "tilda": {
      "url": "https://tilda.ru/api/mcp/",
      "headers": {
        "Authorization": "Bearer mcp_tilda_dfd6dcec18c24670a7ee5fd0b60e61d801bf89a9ed01fc86"
      }
    }
  }
}
```

После смены ключа — перезапуск Cursor / обновление MCP. В чате namespace обычно `user-tilda`.

Ключ создаётся в Тильде: **Профиль → MCP-сервер → Новый ключ** (полный или ограниченный доступ, проект, срок). Показывается **один раз**.

Инструкции Тильды: [help.tilda.cc/mcp](https://help.tilda.cc/mcp), [blog.tilda.cc/mcp-server](https://blog.tilda.cc/mcp-server).

## Проект сайта

| | |
|---|---|
| Название в Тильде | `profaliance` |
| projectid | `4386254` |
| Домен | `https://profaliance.ru` |
| Главная pageid | `21252336` |
| Блок релизов (T123) | recordid `6749304301` |

## Актуальный ключ (временный)

| | |
|---|---|
| Ключ | `mcp_tilda_dfd6dcec18c24670a7ee5fd0b60e61d801bf89a9ed01fc86` |
| Срок | до **~17.12.2026** (выдан на 7 дней около 10–11.12.2026) |
| Где ещё | `~/.cursor/mcp.json` → `mcpServers.tilda.headers.Authorization` |

По истечении: удалить ключ в профиле Тильды → создать новый → обновить этот файл и `mcp.json`.

Не коммитить ключ в публичные репозитории без нужды; в общей KB хранится по явной просьбе владельца для агентов на этой машине.

## Типовые действия агента

- Список проектов: `get_projects`
- Страницы: `get_pages` → `get_page_records` → `edit_record` / `update_record`
- Публикация: `publish_page` (черновик не виден на домене, пока не опубликовать)
- Новый сайт (препрод): `add_new_project` + при необходимости `duplicate_page` / `move_page`; адрес `*.tilda.ws` без своего домена

Перед серией правок страниц — следовать `*_instructions` инструментам MCP, если сервер их предлагает.
