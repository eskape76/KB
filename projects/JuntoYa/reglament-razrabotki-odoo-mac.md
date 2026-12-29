---
title: 'Регламент разработки Odoo JuntoYa: Mac, git, TEST'
tags:
- odoo
- git
- devops
visibility: private
---

# Регламент разработки Odoo JuntoYa: Mac, git, TEST

Канон с 2026-12-24. Заменяет старую формулу «разработка и `git push` с TEST, не с ноутбука».

Наш код пишем на Mac, кладём в наш git, на TEST забираем `git pull`. Код Codeando на TEST только читаем; когда они вносят правки, снимаем файлы со стенда и коммитим в **наш** закрытый хран.

## Контуры и репозитории

| Что | Где |
|---|---|
| TEST | `https://erp.juntoya.com`, БД `odoo19db`, SSH `juntoya-odoo` |
| PROD | не трогать: файлы, git, restart, upgrade, данные |
| Наш код | `eskape76/juntonia-odoo-addons`, ветка TEST `main` |
| Mac, наш код | `/Users/eskape/Documents/Cursor/JuntoYa/juntonia-odoo-addons` |
| TEST, наш код | `/opt/odoo/custom-addons/juntonia-odoo-addons` |
| Код Codeando на TEST | `/opt/odoo/custom-addons/juntoya-odoo` |
| Наш хран снимков Codeando | `eskape76/juntoya-odoo` |
| Mac-зеркало Codeando | `/Users/eskape/Documents/Cursor/JuntoYa/juntoya-odoo` |
| Их GitHub | `code-luis/juntoya-odoo` — нам закрыт, писать туда не нужно |
| Печатные шаблоны | TEST `/opt/odoo/custom-addons/profalianza`; наш хран `eskape76/profalianza-odoo`; на TEST у каталога нет `.git` |

Папка `JuntoYa/addons/` не канон. Канон нашей разработки — `juntonia-odoo-addons`.

Секреты, `.env`, пароли, `/etc/odoo/odoo.conf` в git не класть.

## Источники истины

- Наш код: `origin/main` репозитория `eskape76/juntonia-odoo-addons`.
- Код Codeando: **файлы на TEST**, не Mac и не их git на сервере. Они выкладывают релизом; HEAD их рабочей копии на TEST может отставать от живых файлов.
- Mac не источник истины. Старую копию с Mac на TEST не выкладывать.

## Жёсткие запреты

- Не `rsync` и не `scp` с Mac прямо в `/opt/odoo/custom-addons/`.
- Не править и не заливать файлы в `/opt/odoo/custom-addons/juntoya-odoo/`.
- Не править код на TEST руками, кроме аварийного отката по явной команде владельца.
- Не `push --force`, не `reset --hard`, не чистить чужой dirty tree.
- Не начинать доработку, пока не сверены Mac, `origin` и TEST.
- Не деплоить без предупреждения владельцу: что уедет на TEST, какие модули, какой commit.
- Не коммитить молча dirty tree.
- Никогда не создавать учётные записи пользователей Odoo (`res.users`) без явного разрешения владельца, в том числе для тестов и переноса данных. Каждый внутренний пользователь расходует лицензию Odoo. См. раздел «Учётные записи Odoo».
- Наши фиксы поверх Codeando — отдельный модуль в `juntonia-odoo-addons` с `depends` на их модуль. Чужой модуль не копировать к себе целиком и не патчить.

## Снимок правок Codeando в наш хран

Да: когда Codeando кладёт правки на TEST, мы коммитим этот код в свой хран `eskape76/juntoya-odoo`.

Это архив и история, не право править их модули и не право выкладывать старую копию обратно на TEST.

Порядок:

1. Источник снимка — дерево файлов `/opt/odoo/custom-addons/juntoya-odoo` на TEST.
2. На Mac в зеркале: `./sync-from-vm.sh`. Скрипт забирает файлы с TEST и коммитит в локальное зеркало, если есть дифф.
3. В коммит попадает текущее дерево TEST, включая незакоммиченные файлы подрядчика. HEAD их git на сервере пишется в сообщение только как справка.
4. Push снимка — только в `origin` нашего `eskape76/juntoya-odoo`, без force.
5. После снимка Mac-зеркало Codeando не редактировать.

Снимок делать:

- перед любой нашей доработкой, которая зависит от модулей Codeando;
- сразу после того, как подрядчик выложил релиз на TEST;
- перед выкладкой нашего кода на TEST, если последний снимок старше живых файлов на стенде.

Не делать `git pull` с `code-luis/juntoya-odoo` как замену снимка: доступа нет, а на TEST их git не совпадает с файлами.

## Порядок работы с нашим кодом

Шаги не пропускать.

### 0. Стоп-проверка

- Mac, `juntonia-odoo-addons`: `git status`. Dirty — показать владельцу diff, не коммитить молча.
- TEST, `/opt/odoo/custom-addons/juntonia-odoo-addons`: `git status`. Dirty — СТОП. Показать список файлов. Не `pull`, не `stash`, не discard.
- Сверить HEAD Mac, `origin/main` и TEST. TEST впереди `origin` или деревья разошлись — СТОП, разбор с владельцем.
- Снять свежий снимок Codeando с TEST в наш хран, если зеркало старше стенда.
- Проверить, что с Mac доступен GitHub `eskape76` (`git ls-remote origin HEAD`). Нет доступа — СТОП, не обходить выкладкой файлов напрямую на TEST.

### 1. Забрать актуальное на Mac

- Наш репозиторий: `git fetch origin && git pull --ff-only origin main`.
- `ff-only` невозможен — СТОП.
- Codeando: только снимок с TEST в наше зеркало. Их GitHub не checkout.

### 2. Доработка только на Mac

- Править только `juntonia-odoo-addons`.
- После правки — локальная проверка синтаксиса Python/XML.

### 3. Git

- Commit только по явной команде владельца.
- Push только в `origin` нашего репозитория, ветка `main`, без force.
- Сообщить владельцу hash, список файлов, какие модули менялись.

### 4. Выкладка на TEST

- Только после push в `origin` и только по явной команде владельца.
- На TEST: `git fetch origin && git pull --ff-only origin main`.
- TEST dirty или pull не `ff-only` — СТОП.
- Restart `odoo.service`.
- Установить или обновить затронутые модули (`-i` / `-u`). Без upgrade база не меняется.
- Порядок: restart, затем upgrade. Без рестарта upgrade view часто падает на «field does not exist».
- Smoke: модуль `installed`, версия совпала с manifest, нужный сценарий открывается.
- PROD не трогать.

На TEST remote нашего репозитория: алиас `github.com-juntonia-addons`, ключ `~/.ssh/id_ed25519_github_juntonia_addons`.

### 5. После выкладки

- Если стенд менял подрядчик — снова снять Codeando с TEST в наш хран.
- Не оставлять на TEST незакоммиченные правки.
- Smoke красный — не чинить на сервере. Откат через git на предыдущий commit, restart, upgrade, доклад владельцу.

## Что сказать владельцу перед выкладкой

- Контур: TEST `erp.juntoya.com`.
- Репозиторий и commit.
- Модули к install/upgrade.
- Грязные деревья: Mac / origin / TEST.
- Дата и версия последнего снимка Codeando.
- Подтверждение: Codeando не трогаем, PROD не трогаем.

## Состояние на 2026-12-24, до первого прогона

Пока это не разобрано, pull на TEST делать нельзя.

- Наш репозиторий: `origin/main` = `2307cc8` (2026-12-16). TEST HEAD = `5f6292d` (2026-12-13), dirty `juntonia_brand`, `juntonia_crm`, есть `juntonia_festive/`. Mac HEAD = `2307cc8`, dirty `juntonia_brand`.
- Codeando: на TEST payroll `__manifest__.py` версия `19.0.1.0.24`, mtime 2026-12-21. Их git на TEST HEAD `3e46912` (2026-10-20), дерево dirty. Mac-зеркало `565893b` (2026-12-13), payroll ещё `19.0.1.0.16`. Релиз 21.12 в наш хран не снят.
- С Mac `git@github.com` для `eskape76/juntonia-odoo-addons` и `eskape76/juntoya-odoo` сейчас отвечает `Permission denied (publickey)`. TEST свой `origin` читает.

## Связанные статьи

- `projects/JuntoYa/juntonia-odoo-config/README.md` — пути и `addons_path`.
- `projects/JuntoYa/juntoya-odoo/README.md` — описание нашего храна снимков Codeando.
- `projects/JuntoYa/juntonia-odoo-addons/README.md` — карточка нашего репозитория; при расхождении действует этот регламент.
- `projects/JuntoYa/contractor-odoo-customizations.md` — аудит модулей Codeando.

## Учётные записи Odoo

Правило владельца от 2026-12-29.

- **Запрещено** создавать учётные записи пользователей Odoo (`res.users`) без явного разрешения владельца. Это касается и TEST, и PROD, и временных тестовых учёток, и переноса данных между контурами.
- Причина: каждый активный внутренний пользователь расходует платную лицензию Odoo Enterprise. При превышении Odoo требует доплату и блокирует базу.
- На TEST штатно только две рабочие учётные записи: учётка Лии (`liya@kupchina.ca`, администратор) и `testuser` для тестов.
- Для проверки прав и сценариев использовать `testuser`. Если нужна другая учётка, остановиться и спросить владельца.
