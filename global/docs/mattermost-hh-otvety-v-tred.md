# Mattermost HH: отвечать в тред, а не новым сообщением

Сервер: `https://mattermost.pyn.ru` (переменные окружения `HH_MM_URL`, `HH_MM_TOKEN`). Доступ — только с включённым VPN AnyConnect. Клиент-обёртка: `ЗУПХХ/scripts/mattermost_hh_api.py` (`me`, `post`, `user-by-login`, `my-channels`).

## Правило по умолчанию

Когда агент отвечает **на вопрос собеседника** (личка или канал) — ответ публикуется **в тред** этого сообщения: в `POST /api/v4/posts` передаётся `root_id` = id поста, на который отвечаем.

Новым сообщением в канал (без `root_id`) — только когда поднимается **новая** тема, не связанная с последними постами.

Если отвечаем на пост, который сам является ответом в треде, то `root_id` берём из его поля `root_id` (корень треда), а не id самого поста — Mattermost не поддерживает вложенные треды.

## Как найти id поста и DM-канала

Свой id и id собеседника:

```bash
curl -s -H "Authorization: Bearer $HH_MM_TOKEN" "$HH_MM_URL/api/v4/users/me"
curl -s -H "Authorization: Bearer $HH_MM_TOKEN" -H "Content-Type: application/json" \
  -X POST -d '{"term":"subbotin"}' "$HH_MM_URL/api/v4/users/search"
```

DM-канал (метод идемпотентный: вернёт существующий канал, если он есть):

```bash
curl -s -H "Authorization: Bearer $HH_MM_TOKEN" -H "Content-Type: application/json" \
  -X POST -d '["<мой_user_id>","<его_user_id>"]' "$HH_MM_URL/api/v4/channels/direct"
```

Последние сообщения канала (в ответе `posts` — словарь, сортировать по `create_at`; у каждого поста есть `id` и `root_id`):

```bash
curl -s -H "Authorization: Bearer $HH_MM_TOKEN" "$HH_MM_URL/api/v4/channels/<channel_id>/posts?per_page=60"
```

## Публикация ответа в тред

```bash
curl -s -H "Authorization: Bearer $HH_MM_TOKEN" -H "Content-Type: application/json" \
  -X POST -d '{"channel_id":"<channel_id>","root_id":"<id_поста_вопроса>","message":"текст"}' \
  "$HH_MM_URL/api/v4/posts"
```

Через обёртку:

```bash
python3 ЗУПХХ/scripts/mattermost_hh_api.py post \
  --channel-id <channel_id> --root-id <id_поста_вопроса> --message "текст"
```

## Известные id

| Кто | user_id | DM с e.karasev |
|-----|---------|----------------|
| e.karasev (я) | `xpd4nj7b33ye9xouiinge5nrua` | — |
| Павел Субботин (`p.subbotin`) | `84czuia1qf8rtbcqjjr6fa5obh` | `y9j3qymwjbgz5rqiwrwr1txe6o` |
| Анастасия Арефьева (`a.arefeva`) | `q7hs9oguzpbg7b5uqnqciqy4do` | `qijnedc4o3raum5p8gkki84tgo` (зеркало: `ЗУПХХ/MM_DM_a_arefeva`) |

Логин Mattermost ≠ логин Jira (в Jira тег `[~p.subbotin]`, см. [jira-kommentarii-tagi-vlozheniya.md](./jira-kommentarii-tagi-vlozheniya.md)).
