# Экспорт карточки заявки и трекинга

Runbook для выгрузки страницы заявки **IntraService / Task Manager v3** (`taskmanager.pirgroup.ru`): HTML с перепиской, PDF для приложений к письмам и делам.

→ Оглавление рубрики: [README.md](./README.md)

Проект-источник: `Accounting/` (спор с Нагих, сверки ПВС и др.).  
Эталонная выгрузка: заявка **322760** (01.09.2026).

## URL и формат

| Что | Значение |
|-----|----------|
| Базовый URL | `https://taskmanager.pirgroup.ru/` |
| Карточка заявки | `https://taskmanager.pirgroup.ru/task.ivp/view/{ID}` |
| Пример | `https://taskmanager.pirgroup.ru/task.ivp/view/322760` |

`{ID}` — числовой номер заявки (как в детализациях актов и УФФ).

## Доступ

| Что | Значение |
|-----|----------|
| Аутентификация | **NTLM** (IIS) + cookie **`.ASPXAUTH`** (forms auth после NTLM) |
| Логин | `PIR_TASKMANAGER_USER` → `tdpir\ekarasev` (в `~/.zshenv`) |
| Пароль | `PIR_TASKMANAGER_PASSWORD` (локально, **не в git**) |
| VPN | обычно **не нужен** (корпоративная сеть / домен) |

Проверка переменных:

```bash
echo "$PIR_TASKMANAGER_USER"
test -n "$PIR_TASKMANAGER_PASSWORD" && echo "password: set" || echo "password: MISSING"
```

## Важно: порядок запросов

**Один прямой `curl` на `/task.ivp/view/{ID}` часто не работает** — редирект на `/login.ivp` → `/dashboard.ivp` (список сервисов, не карточка).

Рабочая схема — **два шага с одним cookie-jar**:

1. NTLM-логин → получить `ASP.NET_SessionId` и `.ASPXAUTH`
2. NTLM + cookies → карточка заявки

```bash
TASK_ID=322760
COOKIE_JAR="/tmp/pir_cookies_${TASK_ID}.txt"
OUT_DIR="$HOME/Documents/Cursor/Accounting/data/tm_samples"   # или папка дела
HTML="${OUT_DIR}/tm_${TASK_ID}.html"

rm -f "$COOKIE_JAR"

# 1) сессия
curl -sL --ntlm \
  -u "${PIR_TASKMANAGER_USER}:${PIR_TASKMANAGER_PASSWORD}" \
  -c "$COOKIE_JAR" -b "$COOKIE_JAR" \
  -o /dev/null \
  "https://taskmanager.pirgroup.ru/login.ivp"

# 2) карточка
curl -sL --ntlm \
  -u "${PIR_TASKMANAGER_USER}:${PIR_TASKMANAGER_PASSWORD}" \
  -b "$COOKIE_JAR" -c "$COOKIE_JAR" \
  -o "$HTML" \
  -w "FINAL %{url_effective} HTTP %{http_code} size %{size_download}\n" \
  "https://taskmanager.pirgroup.ru/task.ivp/view/${TASK_ID}"
```

**Признаки успеха:**

- `FINAL .../task.ivp/view/{ID} HTTP 200`
- размер HTML **> 50 KB** (типично 100–150 KB с длинной перепиской)
- в файле есть `<span id="taskname">` и `<div class="lifetime">`

**Признаки ошибки:**

| Симптом | Причина |
|---------|---------|
| HTTP 401, «You are not authorized» | нет NTLM или истёк пароль |
| `dashboard.ivp` в финальном URL | не выполнен шаг 1 (логин) |
| HTML ~20 KB, `<tablecontroller value="dashboard">` | попали на дашборд, не на заявку |
| только `cookies_live.txt` без NTLM | cookie протухла (401) |

## Структура HTML (что извлекать)

| Блок | Селектор / маркер | Содержимое |
|------|-------------------|------------|
| Номер и тема | `#taskname` | `322760. WMS Горки 2, …` |
| Реквизиты | `.formheader`, поля формы | статус, сервис, исполнители, дедлайн |
| История | `.lifetime` | события + комментарии |
| Комментарий | `.itemcomments` + `.comment` | текст, автор, дата |
| Автор | `.lifetime-user` | ФИО (напр. «Нагих Сергей Андреевич») |

В UI по умолчанию часть событий скрыта (`class="item hidden"`, `nocomments hidden`). Для полного PDF/HTML **убрать `hidden`** или раскрыть всё программно.

Фильтр по автору (пример):

```bash
rg -n "Нагих|lifetime-user" "$HTML"
```

## CSS (оформление как в трекере)

Стили подтягиваются с сервера (NTLM):

```bash
BASE="https://taskmanager.pirgroup.ru"
CSS_DIR="/tmp/pir_css"
mkdir -p "$CSS_DIR"
for css in css/master.css css/themes/intraservice.css css/task/task.css css/autocomplete/autocomplete.css; do
  curl -sL --ntlm -u "${PIR_TASKMANAGER_USER}:${PIR_TASKMANAGER_PASSWORD}" \
    -o "$CSS_DIR/$(basename "$css")" "$BASE/$css"
done
```

## PDF через Chrome Headless

**Не печатать сырой HTML с `<base href="https://taskmanager.pirgroup.ru/">`** — Chrome зависает на внешних ресурсах.

Собрать **офлайн print-HTML**: inline CSS, без меню/скриптов, блок `#lifetime` целиком.

```bash
HTML_PRINT="${OUT_DIR}/tm_${TASK_ID}_print.html"
PDF="${OUT_DIR}/PIR_${TASK_ID}_трекинг.pdf"

python3 "$HOME/Documents/Cursor/knowledgebase/docs/pir-taskmanager/scripts/build_print_html.py" \
  --input "$HTML" \
  --output "$HTML_PRINT" \
  --css-dir "$CSS_DIR" \
  --task-id "$TASK_ID"

"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless=new \
  --disable-gpu \
  --no-sandbox \
  --no-pdf-header-footer \
  --virtual-time-budget=10000 \
  --run-all-compositor-stages-before-draw \
  --print-to-pdf="$PDF" \
  "file://${HTML_PRINT}"
```

Копия в Загрузки (по запросу):

```bash
cp "$PDF" "$HOME/Downloads/"
```

**Ограничения PDF:** нет иконок статусов (картинки с сервера не вшиты); это печатная версия переписки, не скриншот UI.

## Именование файлов

| Файл | Назначение |
|------|------------|
| `tm_{ID}.html` | сырой HTML с сервера |
| `tm_{ID}_print.html` | офлайн-версия для печати |
| `PIR_{ID}_{краткое_название}_трекинг.pdf` | итоговый PDF |

Пример: `PIR_322760_WMS_Горки2_Хохланд_трекинг.pdf`

Для дел в `Accounting/ИП_Нагих_Спор_по_актам_202608/` — класть рядом с документами спора или в `Accounting/data/tm_samples/`.

## Пакетная выгрузка списка заявок

Списки ID — в детализациях актов, `have.txt` / `want.txt` / `missing.txt` в `Accounting/data/tm_samples/`.

```bash
for TASK_ID in 322760 322262 323757; do
  COOKIE_JAR="/tmp/pir_cookies_${TASK_ID}.txt"
  HTML="$HOME/Documents/Cursor/Accounting/data/tm_samples/tm_${TASK_ID}.html"
  rm -f "$COOKIE_JAR"
  curl -sL --ntlm -u "${PIR_TASKMANAGER_USER}:${PIR_TASKMANAGER_PASSWORD}" \
    -c "$COOKIE_JAR" -b "$COOKIE_JAR" -o /dev/null \
    "https://taskmanager.pirgroup.ru/login.ivp"
  curl -sL --ntlm -u "${PIR_TASKMANAGER_USER}:${PIR_TASKMANAGER_PASSWORD}" \
    -b "$COOKIE_JAR" -o "$HTML" \
    "https://taskmanager.pirgroup.ru/task.ivp/view/${TASK_ID}"
  sleep 1
done
```

Между запросами — пауза 1–2 с (IIS 6 / старый бэкенд).

## Архив образцов

`Accounting/data/tm_samples/` — ранее скачанные карточки, cookie-файлы (исторические), `parsed_*.json`.

| Файл | Назначение |
|------|------------|
| `cookies_live.txt`, `cookies.txt` | **не использовать как единственный способ auth** — быстро протухают |
| `headers1.txt`, `headers2.txt` | пример NTLM-handshake |
| `tm_325531.html` и др. | эталоны разметки |
| `task.js` | клиентский JS карточки (переключатель «только комментарии») |

## Поведение агента

1. Перед выгрузкой — проверить `PIR_TASKMANAGER_*`.
2. Всегда **login → view**, проверить финальный URL и размер HTML.
3. Для PDF — только офлайн print-HTML, не прямой URL в Chrome.
4. Пароль **не коммитить**, не дублировать в чат без необходимости.
5. По умолчанию сохранять в папку дела пользователя; копию в `~/Downloads` — если попросили.
6. В ответе пользователю: путь к PDF, число страниц, кратко — есть ли комментарии нужного автора.

## Связанные материалы

- Спор с Нагих: `Accounting/ИП_Нагих_Спор_по_актам_202608/` — заявки 322760, 322262, 323757 …
- NTT / OptiTrade: ссылки на `taskmanager.pirgroup.ru/task.ivp/view/325448` в `NTT/325448/`
- Загрузки Mac: [macos-zagruzki.md](../macos-zagruzki.md)

Проверено: 01.09.2026 — заявка 322760, PDF 9 стр., комментарии Нагиха извлечены.
