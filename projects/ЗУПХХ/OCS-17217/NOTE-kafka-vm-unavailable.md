# OCS-17217: NOTE Kafka с Parallels VM

**Дата:** 09.12.2026. **ИБ:** `hhrm_uz_ekarasev` на `10.211.55.4`.

## Факт

Правило `EDP.Kafka.Consume` отрабатывает шаги до `ВыполнитьМетодВнешнегоВебСервиса` (GET offsets), затем ~75 с и:

`Не могу установить соединение` → `HTTPСоединение.Получить` к `comm-prod-kafka-rest-edp.it.pyn.ru` (`КоннекторCore` ~3104).

VPN AnyConnect на Mac **не** даёт маршрут процессу `rphost` внутри Ubuntu VM. Пакеты в sessionStorage по Consume - только `initiative_response_*.json` с code 500, не сообщения Kafka.

## Решение владельца

Отладку взаимодействия с Kafka вести **на сервере клиента**, не на локальной VM.

## Следствие для плана

- LocalBase / Settings на VM оставляем (конфиг данных).
- Smoke Registration / сериализация - локально после вырезания FX.
- Consume/Produce / offsets - вне scope VM.
