# Wiki HH (Confluence)

Корпоративная вики HeadHunter: Confluence на `https://wiki.hh.ru`.

## Доступ

| Что | Значение |
|-----|----------|
| URL | `https://wiki.hh.ru` |
| Токен | `HH_WIKI_TOKEN` — Personal Access Token Confluence |
| Auth | `Authorization: Bearer $HH_WIKI_TOKEN` |
| VPN | **Cisco AnyConnect** к сети HH обязателен для REST из Mac |

Без VPN: пустой ответ, HTML вместо JSON, таймаут — это не «битый токен», а нет маршрута.

`HH_JIRA_TOKEN` для wiki **не подходит** (часто `authorized:false` / 404 ContentId). Нужен отдельный PAT вики.

### Куда положить токен

В `~/.zshrc` (или `~/.zprofile`):

```bash
export HH_WIKI_TOKEN='…'
```

После правки: `source ~/.zshrc` и **перезапуск Cursor**, чтобы агент увидел переменную.

Токен и куки **не** вставлять в чат и **не** коммитить в git.

## REST: прочитать страницу по pageId

Из URL вида `https://wiki.hh.ru/pages/viewpage.action?pageId=579704756` берётся `pageId`.

```bash
curl -sS \
  -H "Authorization: Bearer $HH_WIKI_TOKEN" \
  -H "Accept: application/json" \
  "https://wiki.hh.ru/rest/api/content/579704756?expand=body.storage,version,space"
```

Успех: HTTP **200**, в JSON поля `title`, `id`, `space`, `body.storage.value` (HTML storage format Confluence).

Проверка только кода ответа:

```bash
curl -sS -o /dev/null -w "%{http_code}\n" \
  -H "Authorization: Bearer $HH_WIKI_TOKEN" \
  -H "Accept: application/json" \
  "https://wiki.hh.ru/rest/api/content/579704756?expand=body.storage"
```

Пример успешной проверки (2026-07): страница `579704756` — «Kafka - прод», space `HS`.

### Если Bearer даёт 401

Некоторые инсталляции Confluence принимают PAT как пароль Basic:

```bash
curl -sS \
  -u "ЛОГИН:$HH_WIKI_TOKEN" \
  -H "Accept: application/json" \
  "https://wiki.hh.ru/rest/api/content/579704756?expand=body.storage"
```

Логин — тот же, под которым создан PAT. На wiki.hh.ru (проверка 2026-07) достаточно Bearer.

## Запасной вариант: сессионная кука

Если PAT недоступен: из браузера (DevTools → Application → Cookies → `wiki.hh.ru` или Network → Request Headers → `Cookie`) скопировать сессию в:

```bash
export HH_WIKI_COOKIE='JSESSIONID=…; …'
```

```bash
curl -sS \
  -H "Cookie: $HH_WIKI_COOKIE" \
  "https://wiki.hh.ru/pages/viewpage.action?pageId=579704756"
```

Кука протухает при логауте и по TTL; для агента предпочтителен `HH_WIKI_TOKEN`.

## Поведение агента

- Перед вызовами REST убедиться, что VPN включён и `HH_WIKI_TOKEN` задан.
- Не подставлять выдуманное содержимое страниц при недоступности API — явно писать «нужен VPN / токен» или просить пользователя вставить текст.
- Разовый разбор: достаточно экспорта/копии страницы в чат или файл задачи в репозитории проекта (не обязательно класть всю вики в knowledgebase).

## Связанные сервисы HH

| Сервис | Переменная | Документ |
|--------|------------|----------|
| Jira | `HH_JIRA_TOKEN` | [jira-worklog-publikaciya.md](./jira-worklog-publikaciya.md) |
| Mattermost | `HH_MM_TOKEN`, `HH_MM_URL` | репозиторий ЗУПХХ: `scripts/mattermost_hh_api.py` |
| Wiki | `HH_WIKI_TOKEN` | этот файл |
