# InvoiceSync — QA-RESULT (hotfix org-filter + UI container)

**Дата:** 2026-10-10 01:48 (Europe/Moscow)  
**Роль:** qa  
**Круг:** 2 (повтор после заливки Content)  
**Вход:** [20261010_014733_InvoiceSync_DEVELOPER-FORWARD-QA-org-filter-ui-container.md](../20261010_014733_InvoiceSync_DEVELOPER-FORWARD-QA-org-filter-ui-container.md)  
**CR:** одобрен ([CODEREVIEW → QA](../20261010_013851_InvoiceSync_CODEREVIEW-FORWARD-QA-org-filter-ui-container.md))

## Резолюция

**готово к приёмке**

Major круга 1 (Content без `InvoicePreparation` на ИБ КЦ) закрыт. Acc e2e АП1–АП3 — блокер среды (404), не дефект кода hotfix; static + CR по org-фильтру ок.

## Покрытие критериев приёмки (точечный hotfix)

| ID | Критерий | Статус |
|----|----------|--------|
| АП1 | Поиск в окне дат не цепляет чужую орг | static **ок**; e2e Acc **отложен** (404) |
| АП2 | `invoiceId` / счёт чужой орг → `code 500` | static **ок**; e2e Acc **отложен** |
| АП3 | Создание нового — целевая орг | static **ок**; e2e Acc **отложен** |
| АП4 | В Content `Биллинг` + не в КИ (`UseStandardCommands=false`) | **ок** |
| АП5 | РН `ВыполненныеРаботы` в Биллинг | **ок** |

## Self-check KC (QA, 01:48 MSK)

| Поле | Ожидание | Факт |
|------|----------|------|
| `code` | 200 | 200 |
| `invoicePreparationInBilling` | true | **true** |
| `registerInBilling` | true | true |
| `useStandardCommands` | false | false |
| `templateBytes` | 10255 | 10255 |

В `contentNames` есть `Обработка.InvoicePreparation` и `РегистрНакопления.ВыполненныеРаботы`.

## Acc executeBody

`http://10.211.55.4/v8_Debet51_Acc/hs/connectorapi/execquery` → **404**. Сценарии B не гонялись — зафиксировано как блокер среды для владельца / отдельного прогона.

## Негативные кейсы

1. Организация не найдена по ИНН → 500 — static ok  
2. Контрагент не найден → 500 — static ok  
3. Битый `pvsDate` → 500 — static ok  
4. Несуществующий `invoiceId` → 500 — static ok  
5. Невалидный UUID `invoiceId` — minor (наблюдение, вне скоупа)  
6. Acc недоступен — блокер среды  

## Чеклисты

- общий QA: **15/17** (Acc happy-path / e2e org — отложены средой; handoff — этот прогон)
- эталон connector: **7/10 применимых** (token-smoke / Acc happy-path вне скоупа hotfix)

## Дефекты

Нет blocker / major по коду и метаданным КЦ.

Открыто вне дефекта hotfix:
- Acc connectorapi 404 — e2e АП1–АП3
- minor: невалидный `invoiceId` (не UUID)

## Возврат

- аналитику: —
- архитектору: —
- разработчику: —
- владельцу / тимлиду: приёмка hotfix; Acc e2e — когда жив connectorapi + EPF на приёмнике
