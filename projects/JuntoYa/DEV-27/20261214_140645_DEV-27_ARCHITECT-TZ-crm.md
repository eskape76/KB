# DEV-27 — муниципалитет ↔ провинция (CRM-23) — ТЗ

**Jira:** [DEV-27](https://drfintech.atlassian.net/browse/DEV-27)  
**Дата:** 2026-12-14 (Europe/Moscow)  
**Роль:** architect  
**Протокол приёмки:** CRM-23, фаза 1  
**Модуль:** `addons/juntonia_crm`  
**Связь:** hotfix DEV-1 [municipality domain](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-1/20261209_DEV-1_HOTFIX-municipality-domain-license-160.md)

---

## Назначение

На карточках **lead**, **opportunity** (та же форма) и **res.partner** (вкладка Juntonia Profile) обеспечить целостность **State (провинция)** ↔ **Municipality**: при выбранной провинции список муниципалитетов только из неё; несовместимую пару нельзя сохранить; при пустой провинции — полный каталог (158), **без регрессии** DEV-1.

---

## Термины

| Термин | Определение |
|--------|-------------|
| **State / Province** | `state_id` на `crm.lead` / `res.partner` |
| **Municipality** | `juntonia_municipality_id` → `juntonia.crm.municipality` (`state_id` required) |
| **Регресс DEV-1** | Lead/partner **без** State: поиск `San Felipe` в Municipality находит seed |

---

## Функциональные требования

- **ФТ1:** State = **Santiago (DO)** → dropdown Municipality содержит только муниципалитеты с `state_id` Santiago (напр. Santiago de los Caballeros, Tamboril, Licey al Medio), **без** Azua (провинция Azua).
- **ФТ2:** State пустой → Municipality: доступен **весь** каталог (158 записей), name_search `San Felipe` без предварительного State — **PASS** (DEV-1).
- **ФТ3:** При смене `state_id` на значение, не совпадающее с текущим `juntonia_municipality_id.state_id`, поле **Municipality очищается** при сохранении (onchange + write). Сообщение пользователю через стандартное исчезновение значения; отдельный blocking error на смене провинии **не** требуется (решение по умолчанию; см. открытые вопросы).
- **ФТ4:** `@api.constrains` на `crm.lead` и `res.partner`: если оба поля заданы, `juntonia_municipality_id.state_id` must equal `state_id`.
- **ФТ5:** Те же правила на **opportunity** (общая модель `crm.lead`).
- **ФТ6:** RPC `write` с State=Santiago + Municipality=Azua → `ValidationError`.

---

## Нефункциональные требования

- **НФТ1:** Odoo 19 web — domain только из onchange **недостаточен** (зафиксировано в DEV-1 hotfix); UI-фильтр по [ADR-DEV-27-001](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-27/docs/adr/20261214_DEV-27_ADR-crm-municipality-ui-domain.md).
- **НФТ2:** Снимок municipality на opportunity при конвертации (`_juntonia_prepare_opportunity_vals`) не ломаем; constraint проверяет актуальную пару на записи.
- **НФТ3:** Seed 158 муниципалитетов не менять.

---

## Ограничения и допущения

- Scope: **lead + partner + opportunity** (одинаковая логика на `crm.lead` и partner tab).
- Park/Zone domain не трогаем.
- Google Places / нормализация адреса — OUT.

---

## Критерии приёмки

1. **Дано** новый lead, State=Santiago (DO), **когда** открыть Municipality, **тогда** нет Azua; есть Tamboril / Santiago de los Caballeros.
2. **Дано** lead State=Santiago, Municipality=Tamboril, **когда** сменить State на Azua и сохранить, **тогда** Municipality очищено, сохранение успешно.
3. **Дано** новый lead без State, **когда** Municipality → `San Felipe`, **тогда** выбор существующей записи (id из seed Puerto Plata) — **PASS**.
4. **Дано** попытка API write `state_id=Santiago`, `juntonia_municipality_id=Azua`, **тогда** ValidationError.
5. **Дано** res.partner вкладка Juntonia, **когда** повторить 1–4 с `state_id` на карточке партнёра, **тогда** то же поведение.
6. **Дано** opportunity с заполненным State, **когда** Municipality dropdown, **тогда** фильтр по провинции (как п.1).

---

## Открытые вопросы

### К Gennady

- [ ] При смене провинии: согласны с **автоочисткой** Municipality (решение по умолчанию в ФТ3)?
- [ ] CRM-23 воспроизводится на TEST **после** hotfix DEV-1 (Santiago + Azua)?

### К владельцу

- [ ] Подтвердить scope lead + partner + opp.
- [ ] После деплоя — hard reload + при необходимости restart Odoo (как в hotfix notes).

---

## Связанные артефакты

- [Пакет аналитика](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-27/20261214_140340_DEV-27_ANALYST-PACKAGE-crm.md)
- [Архитектура](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-27/20261214_140645_DEV-27_ARCHITECT-ARCHITECTURE-crm.md)
- [ADR UI domain](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-27/docs/adr/20261214_DEV-27_ADR-crm-municipality-ui-domain.md)