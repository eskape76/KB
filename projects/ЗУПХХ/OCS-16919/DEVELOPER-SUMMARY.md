# OCS-16919 — developer summary

**Jira:** https://jira.hh.ru/browse/OCS-16919  
**Дата:** 23.07.2026 (Europe/Moscow)  
**Вход:** `20260723_024409_OCS-16919_ARCHITECT-FORWARD-DEVELOPER-city-for-inform-rewrite-sootvetstvie.md` (ред. 2)  
**Форвард code review:** `20260723_025322_OCS-16919_DEVELOPER-FORWARD-CODEREVIEW-city-for-inform-sootvetstvie.md`

---

## Продукт

Переделка `_КИ` (ред. 2): при `ПарситьJSON` и `ИмяТипа = "Адрес"` подходящие строки выгруженной `ТаблицаКИ` обогащаются из JSON через `Соответствие` (`CITY`→`Город`, `AREA`/`REGION`→`Регион`), затем обычное чтение `Поля`. JSON-хвост с ветвлением по `ИмяПоля` убран.

| Файл | Изменение |
|------|-----------|
| `hrm_dev/CommonModules/ххИнтеграцияEDP/Ext/Module.bsl` | `_КИ`: сигнатура + предобработка + EXTCODE OCS-16919 |
| `hrm_dev/CommonTemplates/ххModel_edp_incoming_individual/Ext/Template.xml` | Expression `city_for_inform`: `..., Ложь, Истина` |

## Partial load

Listfile: `partial_load_city_for_inform_listfile.txt`  
Профиль: `dev` → `hhhrm_31_karasev` (23.07.2026) — ok, UpdateDBCfg ok.

## Самопроверка connectorapi

Порядок: Гюллу → все ФЛ. Профиль `hhhrm_vm`.

### 1. Гюллу (+ Пичугин, дефолт, битый JSON)

```bash
python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
  --profile hhhrm_vm --timeout 120 \
  code-file OCS-16919/connectorapi_city_for_inform_gullu.bsl
```

| Проверка | Результат |
|----------|-----------|
| Гюллу `city_for_inform` | `город Баку` |
| дефолт без 6-го аргумента | пусто |
| Пичугин | `Москва г` (из ТЧ) |
| битый JSON | пусто, без падения |
| `fail` | **0**, `code: 200` |

### 2. Все ФЛ с АдресДляИнформирования

```bash
python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
  --profile hhhrm_vm --timeout 600 \
  code-file OCS-16919/connectorapi_city_for_inform_all_fl.bsl
```

| Метрика | Значение |
|---------|----------|
| total | 4928 |
| from_tc | 4729 |
| from_json | 168 |
| still_empty | 31 |
| regress_tc | **0** |
| exceptions | **0** |
| `fail` | **0**, `code: 200` |

Совпадает со срезом аналитика (~168 выигрыш от JSON, ~31 без ключей).

## Чеклист

- [x] Ред. 2: обогащение через `Соответствие`, нет JSON-хвоста по `ИмяПоля`
- [x] EXTCODE OCS-16919 с `было`/`стало`
- [x] Только `_КИ` + Expression `city_for_inform`
- [x] Самопроверка connectorapi выполнена

## Передача code review

```
OCS-16919 codereview
@knowledgebase/team/crew/codereview/PROMPT.md
@ЗУПХХ/OCS-16919/20260723_025322_OCS-16919_DEVELOPER-FORWARD-CODEREVIEW-city-for-inform-sootvetstvie.md
```
