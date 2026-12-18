# Jira HH: теги пользователей и ссылки на вложения

Дополнение к [jira-worklog-publikaciya.md](./jira-worklog-publikaciya.md). Стиль текстов — в репозитории ЗУПХХ: `docs/jira-kommentarii.md`.

Комментарии в Jira HH рендерятся **wiki-разметкой** (REST API v2, поле `body`). Синтаксис без скобок или с неверным логином остаётся обычным текстом.

## Тег пользователя (mention)

Формат:

```
[~логин_jira]
```

Примеры из живых комментариев OCS: `[~e.karasev]`, `[~p.lovshin]`.

| Неправильно | Правильно |
|-------------|-----------|
| `[~p_subbotin]` | `[~p.subbotin]` |
| `@p.subbotin` | `[~p.subbotin]` |
| `p.subbotin` без скобок | `[~p.subbotin]` |

Логин Jira — **не** логин Mattermost. У Павла Субботина в Jira: `p.subbotin` (точка, не подчёркивание).

Проверить логин перед публикацией:

```bash
curl -sS -H "Authorization: Bearer ${HH_JIRA_TOKEN}" \
  "https://jira.hh.ru/rest/api/2/user/search?username=subbotin"
```

В ответе поле `name` — это логин для `[~…]`.

Тегать коллег только по явной просьбе (см. стиль в `docs/jira-kommentarii.md` в ЗУПХХ).

## Имена объектов метаданных и методов

В комментариях Jira по доработкам 1С указывать **полное имя**: общий модуль (или другой объект) **и** метод через точку, без скобок «в модуле …».

| Неправильно | Правильно |
|-------------|-----------|
| `_ИзвлечьИсториюПлановыхНачислений` (ххИнтеграцияEDP) | `ххИнтеграцияEDP._ИзвлечьИсториюПлановыхНачислений` |
| доработана функция в общем модуле ххИнтеграцияEDP | доработана `ххИнтеграцияEDP._ИзвлечьИсториюПлановыхНачислений` |

То же для процедур и других модулей: `ИмяМодуля.ИмяМетода`.

Источник: практика e.karasev, OCS-16464 (2026-06).

## Ссылка на файл (вложение к заявке)

Вложение должно быть **уже прикреплено к той же заявке**, на которую пишется комментарий.

Формат wiki-ссылки на вложение:

```
[^имя_файла.расширение]
```

Пример в тексте комментария:

```
Параметры участника в файле [^edp_incoming_compensation.json].
```

| Неправильно | Правильно |
|-------------|-----------|
| `^edp_incoming_compensation.json` | `[^edp_incoming_compensation.json]` |
| `файл edp_incoming_compensation.json` без wiki | `[^edp_incoming_compensation.json]` |

Если `[^…]` не стал кликабельной ссылкой — запасной вариант, явный URL:

```
[edp_incoming_compensation.json|https://jira.hh.ru/secure/attachment/3824327/edp_incoming_compensation.json]
```

ID вложения взять из ответа API при загрузке (поле `id` или `content`).

## API: вложение + комментарий

VPN AnyConnect обязателен. Токен: `HH_JIRA_TOKEN`.

Загрузить файл:

```bash
curl -sS \
  -H "Authorization: Bearer ${HH_JIRA_TOKEN}" \
  -H "X-Atlassian-Token: no-check" \
  -F "file=@/path/to/edp_incoming_compensation.json" \
  "https://jira.hh.ru/rest/api/2/issue/OCS-16464/attachments"
```

Опубликовать комментарий:

```bash
curl -sS -X POST \
  -H "Authorization: Bearer ${HH_JIRA_TOKEN}" \
  -H "Content-Type: application/json" \
  --data '{"body":"… [^edp_incoming_compensation.json].\n\n[~p.subbotin] …"}' \
  "https://jira.hh.ru/rest/api/2/issue/OCS-16464/comment"
```

Исправить уже опубликованный комментарий:

```bash
curl -sS -X PUT \
  -H "Authorization: Bearer ${HH_JIRA_TOKEN}" \
  -H "Content-Type: application/json" \
  --data '{"body":"…"}' \
  "https://jira.hh.ru/rest/api/2/issue/OCS-16464/comment/{commentId}"
```

Порядок: сначала `attachments`, потом `comment` со ссылкой `[^имя_файла]`.

## Чеклист перед отправкой

1. Логин в `[~…]` сверен через `user/search`.
2. Файл загружен к заявке; имя в `[^…]` совпадает с `filename` в ответе API.
3. В тексте `[^file.json]`, не `^file.json`.
4. В комментарии нет git, Cursor, путей на диске (`~/Downloads/…`) — только wiki-ссылка на вложение.
5. Методы и процедуры — полное имя `ИмяМодуля.ИмяМетода` (см. раздел выше).

Источник кейса: OCS-16464 (2026-06-10).
