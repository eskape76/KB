# DEV-27 — данные для ТЗ: муниципалитет привязан к провинции (CRM-23)

**Jira:** [DEV-27](https://drfintech.atlassian.net/browse/DEV-27)  
**Дата:** 2026-12-14 (Europe/Moscow)  
**Протокол приёмки:** CRM-23, фаза 1, 11.12.2026

---

## Контекст

На **новом лиде** выбрана провинция **Santiago**, в поле **Municipality** в списке доступен **Azua** (муниципалитет провинции Azua); значение сохранилось. ТЗ и описание фазы 1 требуют: муниципалитет подчинён провинции; на форме список сужается по выбранной провинции; несовместимую пару нельзя сохранить.

Просмотрено: Jira, триаж, ТЗ §приложение «Муниципалитет», `Описание-доработок-CRM-фаза1.md` §3.1, код `addons/juntonia_crm/`, hotfix DEV-1 [20261209_DEV-1_HOTFIX-municipality-domain-license-160.md](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-1/20261209_DEV-1_HOTFIX-municipality-domain-license-160.md), bug report [20261209_DEV-1_BUG-municipality-not-selectable-without-state.md](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-1/20261209_DEV-1_BUG-municipality-not-selectable-without-state.md).

---

## Назначение (черновик)

Гарантировать целостность связки **провинция (State) ↔ Municipality** на карточках CRM/клиента: UI не предлагает чужие муниципалитеты; сервер не сохраняет несовместимую пару, в т.ч. после смены провинции.

---

## Термины

| Термин | Определение |
|--------|-------------|
| **Province / State** | Поле `state_id` на `crm.lead` / `res.partner` (локализация DO). |
| **Municipality** | Справочник `juntonia.crm.municipality`, у каждой записи обязателен `state_id`. |
| **Azua** | Муниципалитет провинции **Azua**, не Santiago — факт из seed `juntonia_municipality_data.xml`. |

---

## Границы

**В scope:**

- Форма **лида** (основной сценарий CRM-23).
- Согласованное поведение на **opportunity** (тот же inherit формы) и **res.partner** (профиль клиента), если поля Municipality там же используются.
- Фильтрация списка Municipality при заданной провинции.
- Серверная защита при **write** (несовместимая пара / municipality не из province).
- Поведение при **смене провинции** (очистка municipality или блокировка сохранения) — по ТЗ и ответу Gены.

**Вне scope:**

- Обновление seed 158 муниципалитетов / Punta Cana в списке.
- Нормализация адреса / Google Places (S14 OUT).
- Парк/зона (отдельный справочник, другой domain).

**Связь с DEV-1 hotfix:** исправление «пустой State → каталог пуст» (убран статический `domain` из view) задокументировано как основной UX-фикс; приёмка CRM-23 указывает на **обратную** проблему — при **заполненном** State фильтр **не работает** на стенде приёмки.

---

## Исходные данные и источники

### ТЗ

- Каждый муниципалитет привязан к провинции; без привязки можно поставить Tamboril в Samaná (пример в ТЗ).
- 32 провинции, 158 муниципалитетов, официальные названия + local name.

### Описание фазы 1 §3.1

«На форме лида/контакта поле Municipality **сужается** по выбранной провинции; если провинция ещё не указана — виден **весь каталог**.»

### Факты из кода

| Компонент | Факт |
|-----------|------|
| `juntonia.crm.municipality` | `state_id` required (`models/juntonia_masters.py`). |
| `crm.lead` | `@api.onchange('state_id')` очищает municipality при несовпадении и возвращает `domain` для `juntonia_municipality_id` (`models/crm_lead.py`). |
| `res.partner` | Тот же onchange (`models/res_partner.py`). |
| Views | В `views/crm_lead_views.xml` и `views/res_partner_views.xml` на `juntonia_municipality_id` **нет** атрибута `domain` (снят hotfix DEV-1). |
| Constraints на lead/partner | **Нет** `@api.constrains` для пары `state_id` + `juntonia_municipality_id`. |
| HOTFIX note | «Web-клиент Odoo 19 **не использует** domain из onchange» — основной фильтр должен быть в **view** или ином механизме, не только onchange. |

### Воспроизведение приёмки (логика)

1. State = Santiago (DO).  
2. Dropdown Municipality показывает Azua → UI domain не ограничивает или ограничение не применяется.  
3. Save без ошибки → нет server constraint.

---

## Допущения

- На лиде поле **State** — это провинция DR (как в сценарии приёмки).
- Версия модуля на стенде приёмки ≥ hotfix `19.0.1.0.1` (view без static domain).
- Opportunity наследует ту же форму — дефект проявится и там, если не исправить на уровне модели/view.

---

## Черновик критериев приёмки

1. **Дано** новый lead, выбрана провинция **Santiago**, **когда** открывается Many2one Municipality, **тогда** в списке только муниципалитеты с `state_id` = Santiago (в seed — например Santiago de los Caballeros, Licey, Tamborill и др.), **без** Azua и других провинций.
2. **Дано** lead с Municipality из Santiago и пользователь меняет State на **Azua**, **когда** сохраняет запись, **тогда** либо Municipality очищается автоматически, либо сохранение блокируется с сообщением (ожидаемое поведение — уточнить с Gеной; ТЗ требует блокировку несовместимой пары).
3. **Дано** State пустой, **когда** открывается Municipality, **тогда** доступен полный каталог (158) — регрессия hotfix DEV-1 **не** сломана.
4. **Дано** попытка сохранить через RPC/API пару State=Santiago + Municipality=Azua, **когда** выполняется write, **тогда** ValidationError (даже если UI обошли).
5. **Дано** карточка компании-клиента с теми же полями, **когда** повторяются шаги 1–4, **тогда** то же поведение (если в scope подтверждён).

---

## Открытые вопросы

### К Gennady

- [ ] Дефект только на **лиде**, или проверяли также **opportunity** и **клиента (res.partner)**?
- [ ] При смене провинии: ожидаете **автоочистку** Municipality или **ошибку** при сохранении со старым значением?
- [ ] CRM-23 на **текущем** TEST повторяется после hotfix DEV-1 (11.12 / 14.12)? Те же шаги Santiago + Azua?

### К владельцу

- [ ] Подтвердить scope: **только lead** vs lead + partner (и snapshot на opportunity).
- [ ] Приоритет реализации: dynamic **domain в view** (зависимость от `state_id`) + **constraint** — оба или достаточно constraint?
- [ ] Нужен ли повторный деплой/restart Odoo на VM для верификации (как в hotfix notes)?

---

## Передаю архитектору

ТЗ на домен municipality↔state с учётом ограничения Odoo 19 (onchange domain), регрессии DEV-1 hotfix и обязательной серверной проверки записи.