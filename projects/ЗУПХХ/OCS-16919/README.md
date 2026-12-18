# OCS-16919 — city_for_inform / парсинг JSON в `_КИ`

[Jira OCS-16919](https://jira.hh.ru/browse/OCS-16919)

## Фокус этого трека (не вся заявка)

В заявке несколько тем (`corporate_email`, подразделения, руководители, `_Закрытые`).  
**Этот трек Экипажа:** незаполненный `city_for_inform` в контракте `edp_incoming_individual` из-за иностранных адресов для информирования.

## Симптом

Expression в модели:

```
_КИ(Объект, "Адрес", "АдресДляИнформирования", "Город, Регион")
```

Для физлица с заграничным адресом (пример: Гафарлы Гюллу Илхам кызы) в ТЧ `КонтактнаяИнформация` поля `Город` / `Регион` пустые, хотя JSON адреса (`Значение`) содержит `city` / `region` / `area`.

## Желаемое направление (владелец), ред. 2

1. В `_КИ` всегда выгружать ТЧ в таблицу значений.
2. Опция `ПарситьJSON` в конце (дефолт `Ложь`); при включении — **обогатить** строки под текущие Виды (тип Адрес, оба `Город`/`Регион` пусты, есть `Значение`) через `Соответствие` leaf→колонка; затем обычное чтение `Поля`.
3. `CITY`→`Город`, `AREA`/`REGION`→`Регион`; порядок ключей `CITY`, `AREA`, `REGION`; первое непустое в пустую колонку; `СокрЛП`; `ИзвлечьАтрибутыСтруктуры`.
4. Scope Expression: только `city_for_inform`. Эвристика Баку — не трогать.
5. База: `hhhrm_31_karasev`. Проверка: сначала Гюллу, потом все ФЛ (разработчик и QA).

## План Экипажа

1. ~~Аналитик~~ — готово
2. ~~Архитектор~~ — готово, ред. 2 ТЗ/архитектуры после замечания владельца по реализации
3. ~~Разработчик~~ → ~~code review~~ → ~~QA~~ → **приёмка владельца** (тимлид: merge-ready)

Паспорт стиля: `knowledgebase/team/experiences/connector/STYLE-PASSPORT.md`

Форварды:

- `20260721_170140_OCS-16919_TEAMLEAD-FORWARD-ANALYST-city-for-inform-json.md`
- `20260721_175939_OCS-16919_TEAMLEAD-FORWARD-ANALYST-owner-answers-city-for-inform.md`
- `20260721_180427_OCS-16919_ANALYST-FORWARD-TEAMLEAD-city-for-inform-data.md`
- `20260722_150504_OCS-16919_ANALYST-FORWARD-TEAMLEAD-owner-answers-izvlech.md`
- `20260723_022127_OCS-16919_TEAMLEAD-FORWARD-ARCHITECT-city-for-inform-tz.md`
- `20260723_022245_OCS-16919_ARCHITECT-FORWARD-DEVELOPER-city-for-inform-parse-json.md` (заменён)
- `20260723_024409_OCS-16919_ARCHITECT-FORWARD-DEVELOPER-city-for-inform-rewrite-sootvetstvie.md` (актуальный ТЗ→dev)
- `20260723_025322_OCS-16919_DEVELOPER-FORWARD-CODEREVIEW-city-for-inform-sootvetstvie.md`
- `20260723_025500_OCS-16919_CODEREVIEW-FORWARD-QA-city-for-inform-sootvetstvie.md`
- `20260723_025820_OCS-16919_QA-FORWARD-TEAMLEAD-city-for-inform-sootvetstvie.md`
- `20260723_025934_OCS-16919_TEAMLEAD-FORWARD-OWNER-city-for-inform-priemka.md` (**приёмка**)

Артефакты аналитика: `ANALYST-DATA-city-for-inform.md`, `ANALYST-gullu-ki-probe.md`, `ANALYST-city-for-inform-coverage.md`, `ANALYST-address-sources-p3.md`

Артефакты архитектора: `ARCHITECT-tz-city-for-inform.md`, `ARCHITECT-architecture-city-for-inform.md` (ред. 2)

Артефакты приёмки: `CODEREVIEW-RESULT-…`, `QA-RESULT-…`, `DEVELOPER-SUMMARY.md`
