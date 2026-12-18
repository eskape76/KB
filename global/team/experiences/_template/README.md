# Шаблон нового эталона опыта

Скопируй эту папку в `experiences/<код>/` и заполни по порядку.

## Шаги добавления нового эталона

1. **Завести папку:**
   ```
   experiences/<код>/
     SOURCE.md
     reviews/
       teamlead.md
       analyst.md
       architect.md
       developer.md
       codereview.md
       qa.md
     STYLE-PASSPORT.md
     REVIEW-CHECKLIST.md
   ```

2. **`SOURCE.md`** — путь к репозиторию, тип, платформа, что входит / что исключено (например, `samples/`, клиентские утилиты).

3. **Ролевые ревью** — независимые, по одной линзе на файл. Не смешивать. Шаблоны рядом ([`reviews/`](./reviews/)).

4. **Сводка → `STYLE-PASSPORT.md`** — выжимка норм для агентов. **Утверждает владелец.**

5. **`REVIEW-CHECKLIST.md`** — производный от паспорта; блоки «Архитектура» и «Код BSL» — для code review, «QA (smoke)» — для QA.

6. **Регистрация:** добавить строку в [`../README.md`](../README.md) и в [`../../crew/README.md`](../../crew/README.md), таблица «Источники стиля».

## Что НЕ кладём в эталон

- Секреты, токены, пароли.
- Клиентские данные (выгрузки, сверки, ТН, ФИО) — это для `clients/<имя>/`, а лучше вовсе вне knowledgebase.
- Промпты ролей — это `crew/`, не `experiences/`.

## Соглашения по именам

- Код эталона: латиница строчная, через дефис (`connector`, `selfstorage-acc`, `zup-hh`).
- Файлы внутри: `SOURCE.md`, `STYLE-PASSPORT.md`, `REVIEW-CHECKLIST.md`, `reviews/<role>.md` — единообразно.
