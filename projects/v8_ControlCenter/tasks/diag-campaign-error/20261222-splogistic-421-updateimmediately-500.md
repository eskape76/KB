---
title: 'ПиР: v83_SPLogistic_Acc, кампания 000000421, шаг 6 UpdateImmediately — 500
  УстановитьМонопольныйРежим (2026-12-22)'
tags:
- control-center
- clientbridge
- обновления-1с
- 1с
visibility: private
---

# ПиР: v83_SPLogistic_Acc, кампания 000000421, шаг 6 UpdateImmediately — 500 УстановитьМонопольныйРежим

Дата сбоя: 2026-12-22 02:35 МСК. Диагностика 2026-12-22 03:05 МСК методом `docs/diagnostika-oshibki-kampanii-reverse-remote.md`, в КЦ ничего не менялось.

Данные (пароли замаскированы): `tasks/diag-campaign-error/data/20261222_splogistic_421_error.json`, `tasks/diag-campaign-error/data/20261222_421_updateimmediately_logs.json`.

## Сбойная строка

| Поле | Значение |
|---|---|
| КЦ | ПиР, `v83_ControlCenter_EKarasev` (алиас `pir`) |
| Кампания | 000000421 «2026-12-21: Базы, подключенные к хранилищу: Обновить», `Запустить` 21.12.2026 21:00 |
| База | `v83_SPLogistic_Acc`, БП КОРП 3.0, сервер `pn-vm-1c01:1545` |
| Шаг | 6 «Выполнить инъекцию UpdateImmediately», обработчик «Инъекция», `Дополнительно = НаименованиеИнъекции="UpdateImmediately"` |
| Код | 500 |
| Начало – Завершение | 22.12.2026 02:33:59 – 02:35:29 (63 с) |
| Идентификатор | `da81e8c5-2ff8-482f-ab65-edae76f71e5c` |
| Причина | `HTTP request returned code 500` / `{InjectionPort ОбщийМодуль.injP_commandHandler.Модуль(415)}: Ошибка при вызове метода контекста (УстановитьМонопольныйРежим)` |
| Фоновое задание | `Задания.ВыполнитьИнъекцию`, «Задание выполнено» 02:33:59–02:35:02 |
| Лог | `\\conf-pi.1c.tdpir.local\1C8Conf_All\UpdateCampaigns\Logs\2026\12\22\da81e8c5-2ff8-482f-ab65-edae76f71e5c.txt`, 10 375 байт |

Запрос: `POST tdpir-vm16.tdpir.local/v83_SPLogistic_Acc/hs/injectionport/createtask`, `command=UpdateImmediately`, `serverAddress=pn-vm-1c01`, `serverPort=1545`, `blockScheduledJobs=false`, `updateImmediately=true`. Ответ IIS: 500, тело — текст исключения выше.

## Лог инъекции (ключевые строки)

```text
02:34:03 infoBaseSetState: Connect to server administration 'pn-vm-1c01' port '1 545' → cluster → infobase
02:34:04 infoBaseSetState: blockSessions: Да, blockScheduledJobs: Нет
02:34:04 infoBaseSetState: Terminate sessions — 9 сеансов DefUser завершены, по 10 «Сеанс с указанным идентификатором не найден»
02:34:04 updateImmediately: Set the Legal property
02:34:10 updateImmediately: Set exclusive mode ON
02:34:10 updateImmediately: Update processing
02:35:02 updateImmediately: Update processing
02:35:02 infoBaseSetState: blockSessions: Нет, blockScheduledJobs: Нет
02:35:02 HTTP 500: injP_commandHandler(415) УстановитьМонопольныйРежим
```

Отличие от успешных прогонов того же шага у NSI (00:00–00:07) и GVEPP (01:11–01:18): там после `Update processing` через 6–7 минут идёт `Set exclusive mode OFF`. У SPLogistic `Update processing` записан дважды с разницей 52 с, `Set exclusive mode OFF` нет, затем исключение на `УстановитьМонопольныйРежим`. Исходников InjectionPort в workspace нет — что именно делает строка 415, не проверено.

## Состояние базы и кампании после сбоя

- Шаги 1–5 — 200: инъекция с DropPatches (21:00–21:06), запрет работы, бэкап `v83_SPLogistic_Acc_2026-12-21-21-08-00.bak`, обновление из хранилища 23:59–02:30 (151 мин, «Обновление конфигурации успешно завершено»), разрешение работы 02:30–02:33.
- Шаг 6 — 500; шаги 7 (GiveMeYourVersion) и 8 (инъекция с UpdatePatches) — `Код=0`, не стартуют.
- Блокировка сеансов снята самой инъекцией (`blockSessions: Нет` в 02:35:02).
- Версия в КЦ — 3.0.213.17 (GiveMeYourVersion не выполнялся); патчи сняты на шаге 1 и не накатаны обратно.
- Обработка обновления ИБ шла 52 с против 6–7 мин у соседей — вероятно, не завершена (гипотеза).
- Соседи по кампании: NSI и GVEPP — 8 × 200.

## Исправление

Ожидает указаний владельца.
