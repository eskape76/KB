# PIR Task Manager (`taskmanager.pirgroup.ru`)

Рубрика базы знаний по корпоративному **IntraService / Task Manager v3** (ТД ПиР, ЭсДиДжи и др.).

Базовый URL: `https://taskmanager.pirgroup.ru/`

## Содержание

| Документ | Тема | Статус |
|----------|------|--------|
| [eksport-trekkinga.md](./eksport-trekkinga.md) | Выгрузка карточки заявки и переписки (HTML, PDF) | готово |
| [sozdanie-zayavok.md](./sozdanie-zayavok.md) | Создание заявок: заявитель, комментарий, статус «выполнена» | готово |
| [controlcenter-istoriya-versiy.md](./controlcenter-istoriya-versiy.md) | ControlCenter: запрос истории релизов ИБ за месяц | готово |

## Доступ (общее)

| Что | Значение |
|-----|----------|
| Аутентификация | NTLM + cookie `.ASPXAUTH` |
| Логин | `PIR_TASKMANAGER_USER` (`tdpir\ekarasev`, `~/.zshenv`) |
| Пароль | `PIR_TASKMANAGER_PASSWORD` (локально, не в git) |

## Артефакты в проектах

| Путь | Назначение |
|------|------------|
| `Accounting/data/tm_samples/` | архив скачанных HTML, cookie-образцы, parsed JSON |
| `Accounting/ИП_Нагих_Спор_по_актам_202608/` | PDF трекинга по заявкам спора |
| `NTT/325448/` | ссылки на заявки OptiTrade |

## Скрипты

| Файл | Назначение |
|------|------------|
| [scripts/build_print_html.py](./scripts/build_print_html.py) | офлайн HTML для печати в PDF |

## Поведение агента

- Материалы по PIR Task Manager искать **сначала в этой рубрике** (`docs/pir-taskmanager/`).
- Новые runbook'и по таскменеджеру добавлять сюда, не размазывать по `docs/` корнем.
- Пароли не коммитить.
