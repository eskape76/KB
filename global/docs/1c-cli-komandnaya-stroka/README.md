# 1С: параметры командной строки (Приложение 7)

Официальное описание интерфейса командной строки «1С:Предприятия» — **Приложение 7** к *Руководству администратора* (выгрузка с ИТС, платформа 8.5.4; команды DESIGNER актуальны и для 8.3.27).

## Файл в базе знаний

| Файл | Назначение |
|------|------------|
| [prilozhenie-7-parametry-komandnoy-stroki.html](./prilozhenie-7-parametry-komandnoy-stroki.html) | Полный HTML-документ (разделы 7.1–7.x) |

Исходник на диске пользователя: `~/Downloads/Приложение 7. Параметры командной строки запуска «1С:Предприятия» : 1С:Предприятие 8.5.4. Документа.html`

Канонический URL ИТС: https://its.1c.ru/db/content/v854doc/src/руководство%20администратора/приложение%207.%20параметры%20командной%20строки%20запуска%20_1с_предприятия_.htm

Кодировка HTML: Windows-1251.

## Как пользоваться агенту

Перед запуском **1С в режиме CLI** (пакетный DESIGNER, `ibcmd`, `rac` и т.п.) — **сверяться с этим HTML**, не выдумывать ключи и параметры.

Для быстрого поиска раздела:

```bash
rg -n 'CheckModules|/Out|LoadConfigFromFiles|DumpConfigToFiles' \
  knowledgebase/docs/1c-cli-komandnaya-stroka/prilozhenie-7-parametry-komandnoy-stroki.html
```

Якоря разделов в HTML: `name="issogl3_7.4.5.3_checkmodules"`, `name="issogl3_7.4.5.2_checkconfig"` и др.

## Часто нужные команды (DESIGNER / 1cv8)

| Команда | § HTML | Runbook |
|---------|--------|---------|
| `/CheckModules` | 7.4.5.3 | [1c-sintaksicheskiy-kontrol-cli-ubuntu-vm.md](../1c-sintaksicheskiy-kontrol-cli-ubuntu-vm.md) |
| `/CheckConfig` | 7.4.5.2 | там же (расширенная проверка конфигурации) |
| `/Out` | общие параметры DESIGNER | там же |
| `/LoadConfigFromFiles` | 7.4.x | [chastichnaya-zagruzka-vygruzka-konfiguracii-ubuntu-vm.md](../chastichnaya-zagruzka-vygruzka-konfiguracii-ubuntu-vm.md) |
| `/DumpConfigToFiles` | 7.4.x | [vygruzka-konfiguracii-v-fayly-ubuntu-vm.md](../vygruzka-konfiguracii-v-fayly-ubuntu-vm.md) |

## Связанные справочники

- Служебные файлы 1С (Приложение 3): [1c-sluzhebnye-fayly/](../1c-sluzhebnye-fayly/)
- Ubuntu VM, кластер: [lokalnaya-virtualka.md](../lokalnaya-virtualka.md)
- Роль admin: [team/crew/admin/PROMPT.md](../../team/crew/admin/PROMPT.md)
- Синтаксический контроль после заливки: [1c-sintaksicheskiy-kontrol-cli-ubuntu-vm.md](../1c-sintaksicheskiy-kontrol-cli-ubuntu-vm.md)
