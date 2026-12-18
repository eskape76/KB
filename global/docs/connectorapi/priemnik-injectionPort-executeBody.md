# Приёмник через InjectionPort + внешняя обработка (`executeBody`)

**Статус:** канон для InvoiceSync / КЦ ↔ Бухгалтерия (2026-10), решение владельца.  
**Зачем:** бизнес-логика приёмника во **внешней обработке** (отладка формой), без новых модулей/расширений в конфы клиента; Коннектор — транспорт и тонкий адаптер.

См. также: [pravilo-executeCode-fragmenty.md](./pravilo-executeCode-fragmenty.md) (альтернатива без InjectionPort), эталоны в `v8_ControlCenter` (`ИнъекцияExecuteBody`, `ИнъекцияGetClassifiers`, `ИнъекцияUpdateImmediately`).

---

## Когда выбирать

| Выбрать EPF + InjectionPort | Не выбирать |
|-----------------------------|-------------|
| На приёмнике уже есть расширение **InjectionPort** (`injP_commandHandler.executeBody`) | InjectionPort нет и ставить нельзя |
| Нужна форма отладки (JSON запрос/ответ) | Достаточно короткого кода в правиле |
| Логику удобно версионировать как обработку в конфе источника (как инъекции КЦ обновлений) | Одноразовый крошечный сценарий |

Альтернатива без InjectionPort — фрагменты `executeCode` в правиле (лимит 1000, склейка `&`) — см. соседний документ.

---

## Контур

```
Источник (Коннектор)
  → JSON: body (base64 .epf) + ключ контракта с данными
  → правило-приёмник Коннектора: только проброс в InjectionPort
  → injP_commandHandler.executeBody(responseStructure, requestStructure, commandParameters)
  → запись temp .epf из requestStructure.body
  → ExternalDataProcessors.Create(...).executeBody(responseStructure, requestStructure, commandParameters)
  → responseStructure (code / reason / …) обратно источнику
```

Правило-приёмник **не** разбирает бизнес-контракт: полученный JSON → вызов InjectionPort.

---

## Контракт `requestStructure`

| Ключ | Обязателен для InjectionPort | Обязателен для EPF | Назначение |
|------|------------------------------|--------------------|------------|
| `body` | да | нет | base64 двоичных данных `.epf` |
| ключ данных (пример: `InvoicePreparation`) | нет | да | сериализованный бизнес-контракт |

Имена полей контракта и типов пакетов — **английские**.

### Отладка формой

В JSON на форме **не** кладут `body` (массивный). Обработка **не должна падать** из‑за отсутствия `body`: падение только при отсутствии/битости бизнес-ключа. Кнопка «Выполнить» вызывает тот же `executeBody(responseStructure, requestStructure, …)`.

Форма: два текстовых поля (запрос / ответ) + кнопка; без сложного hot-reload.

---

## Обязательный API обработки

В модуле объекта внешней обработки:

```bsl
procedure executeBody(responseStructure, requestStructure, commandParameters) export
	// читать бизнес-ключ из requestStructure
	// писать результат в responseStructure (code, reason, …)
endprocedure
```

Сигнатура совместима с загрузчиком InjectionPort (как в фабрике обновлений КЦ).

---

## Где хранить исходник и сборку

По решению InvoiceSync: обработка лежит в **конфигурации КЦ** (исходник + собранные двоичные данные для передачи в `body`), по аналогии с инъекциями в `v8_ControlCenter`. Артефакты правила-приёмника Бух (если нужны тексты адаптера) — в проекте на Mac.

---

## MVP и оптимизация

На MVP источник **каждый раз** передаёт `.epf` в `body` вместе с данными. Размер пакета — осознанный риск; кэш обработки на приёмнике — позже.

---

## Эталон загрузчика (InjectionPort)

Поведение `injP_commandHandler.executeBody` (смысл):

1. Нет/`пустой` `requestStructure.body` → `responseStructure.code = 500`, reason про body.
2. Иначе записать base64 во временный `.epf`, `ExternalDataProcessors.Create(…).executeBody(…)`, удалить файл.

Поэтому при **боевом** вызове через InjectionPort `body` обязателен; при **локальной** отладке формы вызывается метод обработки напрямую — без загрузчика.
