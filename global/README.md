# Knowledge base (Cursor)

Общая база знаний в markdown: инфраструктура, окружения, процедуры. Отдельный **git-репозиторий**; материалы могут попадать сюда **из любого проекта** в `~/Documents/Cursor/`.

Перед записью в эту папку агент Cursor должен спросить: **«Внимание добавление в общую базу знаний — вы уверены?»** (см. `.cursor/rules/knowledgebase-write.mdc`).

## Структура

```
knowledgebase/
  README.md
  docs/          — тематические заметки (.md)
  team/          — Экипаж 1С: виртуальная команда, паспорта стиля, клиенты
  .cursor/rules/ — правила для агента
```

### Экипаж 1С (`team/`)

Виртуальная команда, эталоны опыта (Коннектор и др.), паспорта стиля, позже — промпты ролей в `team/crew/`.

→ [team/README.md](./team/README.md)

Новые материалы кладём в `docs/` с понятным именем файла (латиница, через дефис).

## Содержание `docs/`

| Файл | Тема |
|------|------|
| [lokalnaya-virtualka.md](./docs/lokalnaya-virtualka.md) | Ubuntu VM в Parallels (SSH, 1С, PostgreSQL, SelfStorage) |
| [1c-tonkiy-klient-cli-ubuntu-vm.md](./docs/1c-tonkiy-klient-cli-ubuntu-vm.md) | Тонкий клиент `1cv8c` на VM: CLI, `/Execute` внешних обработок |
| [connectorapi/client-bridge-zapusk-cli.md](./docs/connectorapi/client-bridge-zapusk-cli.md) | Client Bridge: запуск `.epf` через `/Execute` на VM, проверка `1CV8C` |
| [rac-upravlenie-klasterom-ubuntu-vm.md](./docs/rac-upravlenie-klasterom-ubuntu-vm.md) | RAC/RAS: сеансы, `scheduled-jobs-deny`, скрипт запрета РЗ во всех ИБ |
| [macos-zagruzki.md](./docs/macos-zagruzki.md) | «Загрузки» на Mac и пути на Ubuntu VM (`/media/psf/Downloads`, `/media/psf/Yandex.Disk.Downloads`) |
| [vosstanovlenie-ib-iz-dt-ubuntu-vm.md](./docs/vosstanovlenie-ib-iz-dt-ubuntu-vm.md) | Восстановление ИБ из `.dt` на Ubuntu VM (`ibcmd`, без connectorapi в дампе) |
| [zagruzka-cf-v-ib-ubuntu-vm.md](./docs/zagruzka-cf-v-ib-ubuntu-vm.md) | Загрузка `.cf` в ИБ на Ubuntu VM (`DESIGNER /LoadCfg`, `/UpdateDBCfg`) |
| [vygruzka-konfiguracii-v-fayly-ubuntu-vm.md](./docs/vygruzka-konfiguracii-v-fayly-ubuntu-vm.md) | **Полная** выгрузка конфигурации в XML (`/DumpConfigToFiles` → `hrm_dev`) |
| [chastichnaya-zagruzka-vygruzka-konfiguracii-ubuntu-vm.md](./docs/chastichnaya-zagruzka-vygruzka-konfiguracii-ubuntu-vm.md) | **Частичная** загрузка/выгрузка XML; правила по умолчанию; скрипты `vm_*_load_config.sh` |
| [hranilishche-zahvat-i-chastichnaya-zagruzka-cli.md](./docs/hranilishche-zahvat-i-chastichnaya-zagruzka-cli.md) | Хранилище: выборочный захват/помещение (`-Objects`), partial load расширения, пустой пароль CLI, `/UpdateDBCfg` без `-Server` для расширения |
| [publikaciya-ib-ubuntu-apache.md](./docs/publikaciya-ib-ubuntu-apache.md) | Публикация ИБ на Apache (webinst, default.vrd) |
| [connectorapi-endpoints.md](./docs/connectorapi-endpoints.md) | Список URL connectorapi (office + SelfStorage PROD darkwing + VM) |
| [devops-aktualnye-relizy-tipovyh-konfiguracij-1c.md](./docs/devops-aktualnye-relizy-tipovyh-konfiguracij-1c.md) | **Актуальные релизы типовых 1С** из DevOps (`КоннекторПакеты`): БП / БП КОРП / УТ / ЗУП; скрипт `devops_latest_releases.bsl` |
| [zup25-profaliance-hrm25-vedomosti.md](./docs/zup25-profaliance-hrm25-vedomosti.md) | ЗУП 25 `v8_Profaliance_HRM25`: connectorapi, ведомости `ЗарплатаКВыплате`, обмен с ИП Карасевой (`ОперацияБух`) |
| [connectorapi-execquery.md](./docs/connectorapi-execquery.md) | POST /execquery, `S.Вставить("СтруктураОтвета", …)` |
| [connectorapi/](./docs/connectorapi/) | Client Bridge, jsonDocument, примеры; сборка EPF — `build_epf.sh` в [client-bridge.md](./docs/connectorapi/client-bridge.md#сборка-epf-build_epfsh) |
| [connectorapi/bsl-patterns.md](./docs/connectorapi/bsl-patterns.md) | BSL для executeCode: многострочные строки (`\|`), поиск документов, типовые фрагменты |
| [connector-parametry-ampersand-zaciklivanie.md](./docs/connector-parametry-ampersand-zaciklivanie.md) | Коннектор: имена параметров и `&`-подстановка (не префиксы, иначе зацикливание) |
| [edp-individual-documents-vs-additional-info.md](./docs/edp-individual-documents-vs-additional-info.md) | **EDP individual:** ветка `documents` только для EDP (serialize); десериализация документов через `additional_info`; Params у `documents` не заполнять |
| [jira-worklog-publikaciya.md](./docs/jira-worklog-publikaciya.md) | Jira HH: worklog по заявке; комментарий только по запросу пользователя |
| [uff-nashi-razrabotchiki.md](./docs/uff-nashi-razrabotchiki.md) | Наши разработчики для сверки ПВС УФФ ↔ Jira HH (базовый и расширенный состав) |
| [uff-hh-podgotovka-pvs-ostanki-sverka-jira.md](./docs/uff-hh-podgotovka-pvs-ostanki-sverka-jira.md) | **ХХ / подготовка ПВС** — остатки УФФ → приход → сверка worklog Jira → кандидаты «в счёт» (без создания ПВС) |
| [uff-pvs-versii-iz-prihoda.md](./docs/uff-pvs-versii-iz-prihoda.md) | **ПВС: Версия только из прихода** РН ВыполненныеРаботы — не подставлять НачалоДня / произвольный timestamp |
| [uff-zayavka-sinhronizaciya-worklog-jira.md](./docs/uff-zayavka-sinhronizaciya-worklog-jira.md) | **Догрузка worklog Jira → Заявка УФФ** — ТЧ Исполнители + ЖизненныйЦикл, уникальный timestamp версии |
| [jira-ocs-zapros-publikacii-boevaya.md](./docs/jira-ocs-zapros-publikacii-boevaya.md) | Jira OCS: запрос публикации в боевую (переход 91, JSON + `update.comment` про Дубай) |
| [jira-kommentarii-tagi-vlozheniya.md](./docs/jira-kommentarii-tagi-vlozheniya.md) | Jira HH: теги `[~логин]`, ссылки на вложения `[^file]` |
| [jira-profaliance.md](./docs/jira-profaliance.md) | Jira Профальянс (`jira4.profaliance.ru:8080`, проект DBT) |
| [tilda-mcp.md](./docs/tilda-mcp.md) | **Тильда MCP** — Cursor↔profaliance.ru: endpoint, mcp.json, ключ (срок), project/page id |
| [github-eskape76-adminvps.md](./docs/github-eskape76-adminvps.md) | **GitHub eskape76 + AdminVPS** — SSH `45.128.204.34`, nginx, SSL, PAT, publish Basic, ops-repo, план `/iclock/` для SpeedFace |
| [wiki-hh-confluence.md](./docs/wiki-hh-confluence.md) | Wiki HH (Confluence): `HH_WIKI_TOKEN`, REST по `pageId`, VPN |
| [mattermost-hh-otvety-v-tred.md](./docs/mattermost-hh-otvety-v-tred.md) | Mattermost HH: по умолчанию отвечать **в тред** (`root_id`), id постов и DM-каналов |
| [helpdesk-debet51-api.md](./docs/helpdesk-debet51-api.md) | Helpdesk Дебет: REST API, `e.karasev`, сервис ИП Карасева (`serviceid=180`) |
| [pir-taskmanager/](./docs/pir-taskmanager/) | **PIR Task Manager** — экспорт трекинга, [создание заявок](./docs/pir-taskmanager/sozdanie-zayavok.md), [история релизов ControlCenter](./docs/pir-taskmanager/controlcenter-istoriya-versiy.md) |
| [agent-post-task-verification.md](./docs/agent-post-task-verification.md) | После задачи агента: сверка результата и отчёт пользователю |
| [sozdanie-platezhnyh-porucheniy-ekarasev-profaliance.md](./docs/sozdanie-platezhnyh-porucheniy-ekarasev-profaliance.md) | **Создание ПП** в ИП Карасева (`ekarasev`) и ЦВП Профальянс (`profaliance`): шаблон, PDF, DirectBank, эталон РСИЦ/nic.ru |
| [directbank-otpravka-platezhnyh-porucheniy.md](./docs/directbank-otpravka-platezhnyh-porucheniy.md) | DirectBank: отправка ПП из 1С (UI + connectorapi, ИП Карасева) |
| [kommunalka-create-send-directbank-ip-karaseva.md](./docs/kommunalka-create-send-directbank-ip-karaseva.md) | **ИП Карасева: коммуналка** — создать ПП, PDF, DirectBank (эталон май–июль 2026, МВК/МЭС/ЕРЦ/МШ) |
| [kommunalka-dominikanskaya-respublika.md](./docs/kommunalka-dominikanskaya-respublika.md) | **Коммуналка DR** — apt 56 SOV + Solar 23: копипаст Santa Cruz; квитанции ACH = Export as PDF из Mail (не Chrome headless); PDF в `Accounting/доминикана-инвойсы/` |
| [ipsec-office-dominicana-mikrotik.md](./docs/ipsec-office-dominicana-mikrotik.md) | **IPsec Офис↔Доминикана** — MikroTik IKEv2 site-to-site: LAN `172.20.0.0/24`↔`172.20.6.0/24`, HA `172.20.0.190` full egress через Starlink; endpoint `.232`, firewall/NAT грабли |
| [dgm-migracion-uchetki-semya-karasevyh.md](./docs/dgm-migracion-uchetki-semya-karasevyh.md) | **DGM Migración** — учётки семьи: usuario ↔ email ↔ PIN; пароль только в Apple Passwords; досье `2609 ВНЖ Доминикана` |
| [biks-komplekt-dokumentov-ip-karaseva-edo.md](./docs/biks-komplekt-dokumentov-ip-karaseva-edo.md) | **ИП Карасева → БИКС** — счёт + реализация, PDF, отправка акта по ЭДО (Client Bridge, эталон июнь 2026) |
| [vygruzka-upd-xml-edo-diadoc.md](./docs/vygruzka-upd-xml-edo-diadoc.md) | **УПД XML ЭДО → Диадок** — обработка выгрузки, ДОП/СЧФДОП, ID `2BM-`, сохранение в `~/Downloads` |
| [sverka-rekvizitov-kontragenta-1c-kontragent.md](./docs/sverka-rekvizitov-kontragenta-1c-kontragent.md) | **Обязательно перед выпиской документа** — сверка реквизитов контрагента с ЕГРЮЛ через 1С:Контрагент (`РаботаСКонтрагентами`) |
| [publikaciya-summ-s-ukazatelem-valyuty.md](./docs/publikaciya-summ-s-ukazatelem-valyuty.md) | **Публикация сумм** — неразрывный пробел в разрядах, перед `₽`, `%`, `руб.` |
| [profaliance-firmennyj-blank-spiski.md](./docs/profaliance-firmennyj-blank-spiski.md) | **Фирменный бланк ЦВП** — маркированные списки чёрными кружками (не `*`) |
| [profaliance-naimenovanie-po-ustavu.md](./docs/profaliance-naimenovanie-po-ustavu.md) | **Наименование ЦВП по уставу** — «Центр Внедрения Профальянс», все слова с заглавной |
| [profaliance-podpisi-i-dolzhnosti.md](./docs/profaliance-podpisi-i-dolzhnosti.md) | **Подписи от имени ЦВП** — Карасев Е.С. = Руководитель проектов; бланк и договоры — Волчанский Д.Н. |
| [profaliance-nds-politika.md](./docs/profaliance-nds-politika.md) | **НДС ЦВП с 2026** — облагается всё, кроме лицензий на ПП 1С; ИТС 5% в сумме; контроль `СуммаНДС` / XML; брак УПД август 2026 |
| [profaliance-verstka-word-dogovorov-its.md](./docs/profaliance-verstka-word-dogovorov-its.md) | **Верстка Word-договоров ИТС ЦВП** — колонтитул-таблица, 2 строки заголовка, пагинация, подписи в приложении |
| [its-podpiski-uvedomleniya-o-prodlenii.md](./docs/its-podpiski-uvedomleniya-o-prodlenii.md) | **Подписки 1С:ИТС** — отчёт `(Sub)`, отбор завершающихся, письма о продлении на бланке, договор ИТС vs лицензионный |
| [ntt-kontakty.md](./docs/ntt-kontakty.md) | **НТТ контакты** — Веремьёва / Смердова (`ESmerdova@ooontt.ru`); Бивол уволена с 07.09.2026 |
| [ntt-hranilishche-rasshireniya.md](./docs/ntt-hranilishche-rasshireniya.md) | **НТТ хранилища расширений** — `НТТ` и `АдаптерСДГУТ` на `8.5.1.1302`, пользователь `icpm-vm-esk02@v8_NTT_Trade` |
| [zup-uzbekistan-hhrm-uz-ekarasev.md](./docs/zup-uzbekistan-hhrm-uz-ekarasev.md) | **ЗУП Узбекистан** — ИБ `hhrm_uz_ekarasev`, хран `hhhrm_uz_karasev_stage`, XML `ЗУПХХ/hrm_dev_uz` |
| [uff-pvs-createcomplect-detalizaciya.md](./docs/uff-pvs-createcomplect-detalizaciya.md) | **УФФ ПВС → DocFlow/CreateComplect → PDF счёт/УПД/детализация** — чеклист (ЦВП/ХХ и ИП: НТТ/ПиР/ЭсДиДжи) |
| [vygruzka-schet-pdf-downloads.md](./docs/vygruzka-schet-pdf-downloads.md) | **PDF счёта → Загрузки** — `export_schet_pdf_via_connector`, отбор номер+дата+контрагент |
| [profaliance-komplekt-dokumentov-ip-karaseva.md](./docs/profaliance-komplekt-dokumentov-ip-karaseva.md) | **ИП Карасева → ЦВП Профальянс** — 2 счёта + акты, зеркальные ПП с PDF (эталон янв–фев 2026) |
| [schet-na-oplatu-csv-zagruzka.md](./docs/schet-na-oplatu-csv-zagruzka.md) | CSV (Tab) для кнопки «Загрузить» в «Счет на оплату покупателю»; промпт + эталон Аксенов июль 2026 |
| [processing-dokumentov.md](./docs/processing-dokumentov.md) | **Расширение 1С «Процессинг документов»** — архитектура, источники данных, Коннектор; код в `ПроцессингДокументов/` |
| [kassovye-cheki-pochta-avansovye-otchety-cvp.md](./docs/kassovye-cheki-pochta-avansovye-otchety-cvp.md) | **Кассовые чеки → АО ЦВП** — Apple Mail/Exchange, QR, `КассовыйЧекПодотчетногоЛица`, OpenAPI ФНС, сверка с АО (эталон Ozon 04.09.2026) |
| [profaliance-modul-card-volchansky-podotchet.md](./docs/profaliance-modul-card-volchansky-podotchet.md) | **Карточный Модуль ЦВП** `…4424549` → Дт71 Кт51 Волчанский + связь с АО |
| [buhgalteriya/](./docs/buhgalteriya/) | **Бухгалтерия ИП Карасева** — полный каталог (коммуналка, выписки, ЗП, Профальянс, БИКС) из `v8_SelfStorage_Acc` |
| [buhgalteriya-ip-kommunalka-pp.md](./docs/buhgalteriya-ip-kommunalka-pp.md) | ИП Карасева: типовые ошибки ПП коммуналка (кратко) |
| [preprod-katalog-vygruzok.md](./docs/preprod-katalog-vygruzok.md) | Препрод ЗУП ХХ: Запросник → `Сообщить()`; отчёты UI → `D:\e.karasev\` на RDP |
| [preprod-bazy-zup-edp.md](./docs/preprod-bazy-zup-edp.md) | Препрод ЗУП: `ref` баз (ХХ, ЦОЗ, Дубай), `kafkaAllowedSources`, `EDP.LocalBase` |
| [zaprosnik-konsol-koda.md](./docs/zaprosnik-konsol-koda.md) | Запросник 2.0: консоль кода, `РезультатТаблица`, цикл по результату запроса |
| [extcode-1c-hh.md](./docs/extcode-1c-hh.md) | EXTCODE в BSL: `{EXTCODE` / `}EXTCODE`, было/стало (ЗУПХХ) |
| [1c-pometka-udaleniya-po-umolchaniyu.md](./docs/1c-pometka-udaleniya-po-umolchaniyu.md) | **Пометка удаления:** по умолчанию **не** фильтровать; отсекать только по явной просьбе владельца |
| [bsl-kommentarii.md](./docs/bsl-kommentarii.md) | Комментарии в BSL/запросах: по умолчанию нет; только по явной просьбе владельца (кроме EXTCODE) |
| [bsl-identifiers-bez-bukvy-yo.md](./docs/bsl-identifiers-bez-bukvy-yo.md) | Идентификаторы BSL/макетов: буква «ё» запрещена, только «е» (Экипаж) |
| [bsl-mnogostrochnye-stroki.md](./docs/bsl-mnogostrochnye-stroki.md) | BSL: многострочные строки, `Запрос.Текст`, обязательный `\|` на каждом продолжении |
| [bsl-daty-i-period-zapros-vs-kod.md](./docs/bsl-daty-i-period-zapros-vs-kod.md) | BSL: `НачалоДня`/`Дата` в коде vs `НачалоПериода`/`День` в тексте запроса |
| [bsl-optimizaciya-chteniya-i-direktivi-servera.md](./docs/bsl-optimizaciya-chteniya-i-direktivi-servera.md) | BSL: не читать одну ссылку дважды; предпочитать `&НаСервереБезКонтекста` |
| [1c-sluzhebnye-fayly/](./docs/1c-sluzhebnye-fayly/) | Официальное Приложение 3: форматы служебных файлов 1С (`default.vrd`, `logcfg.xml`, `*.v8i`, файл списка объектов и др.) |
| [1c-cli-komandnaya-stroka/](./docs/1c-cli-komandnaya-stroka/) | Официальное Приложение 7: параметры командной строки 1С (DESIGNER, `/CheckModules`, `/Out`, …) |
| [1c-sintaksicheskiy-kontrol-cli-ubuntu-vm.md](./docs/1c-sintaksicheskiy-kontrol-cli-ubuntu-vm.md) | Синтаксический контроль после заливки конфигурации на VM (`/CheckModules -ThinClient -Server`) |

## Проекты рядом

Репозитории в `/Users/eskape/Documents/Cursor/` (например `v8_SelfStorage_Acc`, `ЗУПХХ`) подключают эту папку через **multi-root workspace**:

- `v8_SelfStorage_Acc/v8_SelfStorage_Acc.code-workspace`
- `ЗУПХХ/ЗУПХХ.code-workspace`

→ открывать соответствующий `.code-workspace` в Cursor, а не только каталог проекта.

Код и конфиги — в репо; справочники — здесь.
