---
title: Запуск внешней обработки .epf на сервере 1С через connectorapi executeCode
tags:
- connectorapi
- 1с
- конфигуратор-cli
- ubuntu-vm
visibility: private
---

# Запуск внешней обработки .epf на сервере 1С через connectorapi executeCode

## Описание

Выполнить готовую внешнюю обработку на сервере 1С без тонкого клиента: файл .epf передаётся в тексте executeCode как base64, на сервере пишется во временный файл, открывается `ВнешниеОбработки.Создать(ИмяФайла, Ложь)` и вызывается экспортная функция модуля объекта. Обработка тем же файлом применяется и в боевой базе.

Ограничения:

- логика должна быть в **модуле объекта** (экспортная функция); код формы (`ПриСозданииНаСервере`) на сервере не вызывается. Форма зовёт ту же функцию: `ТекстЛога = РеквизитФормыВЗначение("Объект").ИмяФункции();`
- в модуле объекта код оборачивается в `#Если Сервер Или ТолстыйКлиентОбычноеПриложение Или ВнешнееСоединение Тогда`;
- путь к .epf на шаре `/media/psf/...` процессу сервера 1С обычно недоступен, поэтому base64, а не путь;
- ответ на ЗУП HH (`КоннекторCore`) — через `S.HTTPСервисОтвет`, см. `global/snippets/bsl/executecode-karkas-i-otvet.md`.

Грабли сборки .epf из XML (`/LoadExternalDataProcessorOrReportFromFiles`): если рядом с корневым XML лежит файл вида `<ИмяОбработки>.что-то` (например резервная копия `<Имя>.before.epf`), платформа считает выгрузку плоской и падает с `Файл объекта не существует - …/<Имя>.Form.Форма.xml`. Резервные копии называть с префиксом (`before_<Имя>.epf`). Модуль объекта иерархической выгрузки: `<Имя>/Ext/ObjectModule.bsl`, в корневом XML не регистрируется.

**Когда применять:** выполнить обработку настройки данных (создание доп. реквизитов, заполнение справочников) на стенде и затем в бою одним и тем же .epf; нет клиентского сеанса на VM.

**Ключевые слова:** ВнешниеОбработки.Создать, Base64Значение, ПолучитьИмяВременногоФайла, epf, executeCode, code-file, модуль объекта, внешняя обработка на сервере, LoadExternalDataProcessorOrReportFromFiles, Файл объекта не существует

**Источник:** ЗУПХХ `OCS-17217/doprekvizity/run_epf_via_connectorapi.py`, обработка `OCSFSU-136/ххСоздатьДополнительныеРеквизитыEDP` (проверено 22.12.2026 на `hhrm_uz_ekarasev`).

## Код

Python-обёртка (подставляет base64 и запускает `connectorapi_1c.py code-file`):

```python
import base64, pathlib, subprocess, sys

EPF = pathlib.Path("ИмяОбработки.epf")
CONNECTOR = pathlib.Path.home() / "Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py"
profile = sys.argv[1]
b64 = base64.b64encode(EPF.read_bytes()).decode("ascii")

bsl = f'''УстановитьПривилегированныйРежим(Истина);
ИмяФайла = ПолучитьИмяВременногоФайла("epf");
Base64Значение("{b64}").Записать(ИмяФайла);
Обработка = ВнешниеОбработки.Создать(ИмяФайла, Ложь);
Лог = Обработка.ИмяЭкспортнойФункции();
УдалитьФайлы(ИмяФайла);
ОтветДанные = Новый Структура("code, reason, response", 200, "ok", Новый Структура("log", СтрРазделить(Лог, Символы.ПС)));
S.HTTPСервисОтвет.УстановитьТелоИзСтроки(КоннекторJSON.ПолучитьJSONИзЗначения(ОтветДанные), КодировкаТекста.UTF8);
'''

bsl_path = pathlib.Path(f"run_epf_{profile}.bsl")
bsl_path.write_text(bsl, encoding="utf-8")
res = subprocess.run([sys.executable, str(CONNECTOR), "--profile", profile, "code-file", str(bsl_path)],
                     capture_output=True, text=True)
bsl_path.unlink()
print(res.stdout, res.stderr)
```

Запуск (без лишних переменных окружения коннектора):

```bash
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER python3 run_epf_via_connectorapi.py <profile>
```
