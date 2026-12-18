# BUG — Municipality не выбирается на Lead (демо 2026-12-09)

**Статус:** fixed (2026-12-09, hotfix `19.0.1.0.1`; см. `20261209_DEV-1_HOTFIX-municipality-domain-license-160.md`)  
**Стенд:** erp.juntoya.com / `odoo19db`  
**Контекст:** интерактивное демо TZ, lead `#23` Hotel Playa Dorada  
**Severity:** minor (UX / data domain; не блокирует Confirm RNC / pipeline)

## Симптом

На вкладке JuntoYa Lead / Opportunity поле **Municipality** при вводе `San Felipe` показывает только `Create "San Felipe"` / `Create and edit…` — существующая запись из seed не находится.

Park/Zone `Playa Dorada` при этом выбирается нормально.

## Воспроизведение

1. CRM → Leads → New.
2. City = `Puerto Plata`, Country можно не задавать / задать позже.
3. **State не заполнять.**
4. JuntoYa tab → Municipality → набрать `San Felipe`.

Ожидание: найти `San Felipe` (Puerto Plata) из `juntoya_municipality_data.xml`.  
Факт: только Create…

## Гипотезы (проверить при фиксе)

1. **Domain на пустом `state_id` (наиболее вероятно — баг UX)**  
   View: `addons/juntoya_crm/views/crm_lead_views.xml` —  
   `juntoya_municipality_id` с `domain="[('state_id', '=', state_id)]"`.  
   Onchange `_onchange_juntoya_state_id` тоже режет по `state_id`.  
   На демо State на лиде **не был заполнен** → домен `state_id = False` → каталог пустой, только Create…  
   (Park/Zone без такого domain — поэтому `Playa Dorada` нашлась.)

2. **Seed `state_id` search не сматчился** (проверить на VM count)  
   XML: `search="[('name','=','Puerto Plata'), ('country_id.code','=','DO')]"`.  
   Если имя штата в `base`/l10n отличается — записи не создаются.

3. Комбинация: seed ок + domain маскирует.

## Что сделать при фиксе

- [x] На VM: `juntoya.crm.municipality` count + наличие San Felipe + `state_id` — 158 записей, San Felipe (id 102) → `Puerto Plata (DO)`. Seed в порядке (гипотеза 2 не подтвердилась).
- [x] Сверить имена `res.country.state` DO с search в data XML — seed создал 158 записей, San Felipe привязан к Puerto Plata (DO); расхождений нет.
- [x] UX: при пустом `state_id` не резать каталог в ноль — убран статический `domain` из view (Lead + Partner); onchange: state задан → фильтр по state, пусто → `[]`.
- [x] После фикса — ретест UI PASS (2026-12-09): Lead без State → Municipality `San Felipe` находит seed (после hard reload).

## Не путать с

RNC-дедупом (`101850043` → DEV-1 QA Web Company) — это ожидаемое поведение, не баг municipality.
