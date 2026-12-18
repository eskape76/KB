# Client Bridge — мост HTTP → клиент 1С

**Цель:** Cursor (через connectorapi) выполняет серверный код в базе и делегирует клиентский код (открытие форм, проверка UI) внешней обработке, работающей в интерактивном сеансе.

**Этап:** 1 — согласование требований → [REQUIREMENTS.md](./REQUIREMENTS.md)

**Эталон в Коннекторе:** `~/Documents/Cursor/connector_extension` — команды `Pause` / `pauseAsBackgroundJob`, `executeCode`, модуль `ООП.ФоновоеЗадание`.
