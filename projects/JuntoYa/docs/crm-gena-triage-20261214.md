# Триаж CRM-задач Gennady (метка CRM) — 2026-12-14

**Jira:** https://drfintech.atlassian.net · project DEV · reporter Gennady  
**Контекст:** приёмка фазы 1 `juntonia_crm` (протокол 11.12.2026)  
**Режим handoff:** субагенты  
**Роль:** teamlead

Папки: `DEV-20/` … `DEV-28/`. Чат: переименовать в `CRM-batch teamlead`.

---

## Сводная таблица (триаж + решение architect)

| Ключ | CRM | Суть | Prio | Вердикт | Решение architect | Вопросы к Гене | Дальше |
|------|-----|------|------|---------|-------------------|----------------|--------|
| [DEV-20](https://drfintech.atlassian.net/browse/DEV-20) | CRM-11 | Убрать платную строку расчёта из КП | Highest | Баг | JN-PAY-CALC с `price_unit=0`; сумма = LIC+DEP | Формат тарифа (закрыт ADR); USD; **G3 история S00006/10** | Developer по команде |
| [DEV-21](https://drfintech.atlassian.net/browse/DEV-21) | CRM-14 | Повтор КП на Negotiations | High | Баг | Create/Send на Qual+Neg; sent без cancel | Статус старого КП; стадии после Neg; New Quotation UI | Developer (допущения) |
| [DEV-22](https://drfintech.atlassian.net/browse/DEV-22) | CRM-10 | Payroll Start Month до КП | Medium | Баг | Validate для `payroll_software`; пусто=False | Только payroll?; пустая дата | Developer (допущения) |
| [DEV-23](https://drfintech.atlassian.net/browse/DEV-23) | CRM-09 | Поля клиента RO на продаже | Highest→High | Баг | Related RO + write-guard; лид editable | Список RO (hourly/union); пустой тип; тип на лиде | Developer |
| [DEV-24](https://drfintech.atlassian.net/browse/DEV-24) | CRM-12 | Expected Revenue = первый счёт | Highest | Баг | Sync после **Send**; license+deposit → company currency | Create vs Send; повторные КП; **USD/RD$** | Вместе с **DEV-20** |
| [DEV-25](https://drfintech.atlassian.net/browse/DEV-25) | CRM-03 | Услуга+источник при save лида | Medium | Расхождение ТЗ | constrains+required; skip-context для batch | Ручной vs batch; opp required | Developer + backfill |
| [DEV-26](https://drfintech.atlassian.net/browse/DEV-26) | CRM-20 | Причины закрытия по ТЗ | Medium | Баг | Whitelist `juntonia_tz_catalog` + domain | Списки=seed?; миграция истории; обе формы | Developer |
| [DEV-27](https://drfintech.atlassian.net/browse/DEV-27) | CRM-23 | Municipality по провинции | Medium | Регресс | `_name_search`+constraint+clear; без отката DEV-1 | Lead/opp/partner; автоочистка; TEST | Developer |
| [DEV-28](https://drfintech.atlassian.net/browse/DEV-28) | CRM-15 | Дотест Create contract | High→QA | **Недотест** | Матрица M1–M8 → ветка A/B/C | Admin-only company?; activity?; UX пустого поля | **QA**, не developer |

---

## Статус ролей

| Шаг | Статус |
|-----|--------|
| Teamlead triage + папки | ✅ |
| Analyst DEV-20…28 | ✅ |
| Architect DEV-20…28 | ✅ |
| Developer | ⏸ ждать команду владельца |
| DEV-28 QA | ⏸ назначить исполнителя (матрица M1–M8) |

---

## Рекомендуемый порядок разработки (когда скажешь «кодить»)

1. **DEV-20** (+ затем **DEV-24** в том же/следующем PR)  
2. Параллельно: **DEV-21** + **DEV-22** (один `crm_lead.py` — согласовать merge)  
3. **DEV-23**, **DEV-25** (оба трогают `write()` — хелперы)  
4. **DEV-26**, **DEV-27**  
5. **DEV-28** — только после QA и ветки B

---

## DEV-28 — план тимлида (из форварда architect)

1. Назначить QA (или Гена / владелец) на матрицу M1–M8 из `DEV-28/*_ARCHITECT-TZ-crm.md`.  
2. Пользователи: seller (`testuser` из DEV-1) + admin/Closer.  
3. Протокол → `DEV-28/*_QA-PROTOCOL-…md`.  
4. Вердикт A (закрыть) / B (код по ADR) / C (эскалация).

Форвард: `DEV-28/20261214_140645_DEV-28_ARCHITECT-FORWARD-TEAMLEAD-crm.md`

---

## Артефакты в папках

В каждой `DEV-NN/`: Jira snapshot, TEAMLEAD-TRIAGE (с вопросами к Гене), ANALYST-PACKAGE + FORWARD, ARCHITECT-TZ + ARCHITECTURE + ADR + FORWARD (developer или teamlead).
