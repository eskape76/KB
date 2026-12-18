# TARIFDOC — DEVELOPER-SUMMARY

**Дата:** 2026-12-02  
**Роль:** developer  

**Вход (волна):** [20261202_202623_TARIFDOC_ARCHITECT-FORWARD-DEVELOPER-…](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261202_202623_TARIFDOC_ARCHITECT-FORWARD-DEVELOPER-tarifikaciya-kontragenty-volna.md)  
**Вход (hotfix A4):** [20261202_224431_TARIFDOC_TEAMLEAD-FORWARD-DEVELOPER-a4-inn-length.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261202_224431_TARIFDOC_TEAMLEAD-FORWARD-DEVELOPER-a4-inn-length.md)

**Форвард code review (волна):** [20261202_203920_TARIFDOC_DEVELOPER-FORWARD-CODEREVIEW-tarifikaciya-kontragenty-volna.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261202_203920_TARIFDOC_DEVELOPER-FORWARD-CODEREVIEW-tarifikaciya-kontragenty-volna.md)  
**Форвард code review (A4):** [20261202_224511_TARIFDOC_DEVELOPER-FORWARD-CODEREVIEW-a4-inn-length.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261202_224511_TARIFDOC_DEVELOPER-FORWARD-CODEREVIEW-a4-inn-length.md)

---

## Что сделано

### Hotfix A4 (2026-12-02 22:45 MSK)

- Причина: `ИНН` `Length=12` → платформа усекала 13 цифр до `ПередЗаписью`.
- Фикс: `conf_main/Catalogs/БиллингКонтрагенты.xml` — `Length` **12 → 15**.
- `ПередЗаписью` без изменений: обязателен; только цифры; длина 10–12; уникальность.
- Partial list для admin: [tarifdoc_kc_a4_inn_load_list.txt](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/tarifdoc_kc_a4_inn_load_list.txt).

### Срез A (КЦ) — ранее

- `Справочник.БиллингКонтрагенты` (синоним «Контрагенты»): реквизит `ИНН`, валидация в `ПередЗаписью`.
- Формы списка/элемента; состав подсистем `Биллинг` и `Биллинг.Настройки`; CI OpenList.
- ТЧ `Организации.ИсключенияПоКонтрагентам` не трогалась.

### Волна B — расширение `ТФ_ТарификацияДокументов` (v1.2.0) — ранее

- РС `ТФ_Контрагенты`: измерение `ИмяДокумента`.
- `ТФ_Сервер`: whitelist пользователей; формирование по всем документам с `Организация`; `ПрименитьПакетИСформировать`; MXL → `Base64Строка`.
- HTTP `Тарификация` / RootURL `tarification` / POST `/run`.
- UI настроек: скрыта вкладка документов; «Включаемые пользователи»; колонка вида документа у контрагентов.
- `ТФ_ИзмененияРеквизитов` не менялся.

### Волна B — КЦ — ранее

- Подсистема `Биллинг.Тарификация`.
- `Справочник.БиллингНастройкиТарификации` (1 пакет на организацию) + ТЧ.
- Модули `БиллингТарификацияСервер` / `БиллингТарификацияКлиент` (фон + HTTP + показ MXL).
- Обработка `БиллингТарификацияДокументов` (запуск).
- Права `ОператорКонтрольногоЦентра` на новые объекты.

---

## Самопроверка connectorapi

**Не выполнялась (hotfix A4).** Причина: нужна заливка метаданных КЦ (`Length`) + `/UpdateDBCfg` через admin после CR. Без обновления ИБ сценарий A4 на сервере невоспроизводим корректно.

---

## Чеклист

- [x] Hotfix A4: `Length=15`, бизнес-правило 10–12 сохранено
- [x] Запросы 1.7 в коде уникальности (без изменений в этом hotfix)
- [x] Нет нового `Выполнить()` / COM
- [x] `rg '[ёЁ]'` по ObjectModule — совпадений нет
- [ ] Заливка Length на VM КЦ — admin
- [ ] Ретест QA A4 — после admin
