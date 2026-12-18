# Индекс конфигурации ControlCenter (`conf_main`)

Сгенерировано для быстрой навигации по выгрузке XML. Версия конфигурации: **1.0.45.260209** (имя метаданных: `ControlCenter`). Режим совместимости расширений: **8.3.27**, конфигурации: **8.3.15**.

## Корневые файлы

| Файл | Назначение |
|------|------------|
| `Configuration.xml` | Корень метаданных, состав объектов |
| `ConfigDumpInfo.xml` | Служебная информация выгрузки |
| `Ext/ManagedApplicationModule.bsl` | Модуль управляемого приложения (заголовок, `ПередНачаломРаботыСистемы`) |
| `Ext/MainSectionCommandInterface.xml` | Командный интерфейс основного раздела |

## Подсистемы

- `Subsystems/Справочники`
- `Subsystems/Кампании` (+ `Кампании/Subsystems/Основные`, `Служебные`)
- `Subsystems/Служебные` (+ `Служебные/Subsystems/Инъекции`, `РегистрыСведений`)
- `Subsystems/Инъекции`
- `Subsystems/ИнтерфейсАгентов`
- `Subsystems/Агент`

## Общие модули

| Имя | Путь к модулю |
|-----|----------------|
| КонтрольныйЦентр | `CommonModules/КонтрольныйЦентр/Ext/Module.bsl` |
| КонтрольныйЦентрКлиент | `CommonModules/КонтрольныйЦентрКлиент/Ext/Module.bsl` |
| КонтрольныйЦентрСлужебные | `CommonModules/КонтрольныйЦентрСлужебные/Ext/Module.bsl` |
| КонтрольныйЦентрГлобальныйМодуль | `CommonModules/КонтрольныйЦентрГлобальныйМодуль/Ext/Module.bsl` |
| Задания | `CommonModules/Задания/Ext/Module.bsl` |
| РегламентныеОперации | `CommonModules/РегламентныеОперации/Ext/Module.bsl` |
| СтандартныеПараметры | `CommonModules/СтандартныеПараметры/Ext/Module.bsl` |
| Диспетчеры | `CommonModules/Диспетчеры/Ext/Module.bsl` |
| ООПСлужебный | `CommonModules/ООПСлужебный/Ext/Module.bsl` |
| ООПВызовСервера | `CommonModules/ООПВызовСервера/Ext/Module.bsl` |

## HTTP-сервисы

| Имя | Root URL | Модуль | Шаблоны |
|-----|----------|--------|---------|
| repository | `repository` | `HTTPServices/repository/Ext/Module.bsl` | `/*` GET → startpageget |
| agentsInterface | `agentsinterface` | `HTTPServices/agentsInterface/Ext/Module.bsl` | `/jobs/*` GET → jobsGET |

## Регламентные задания

| Имя | Метод |
|-----|--------|
| ВыполнениеПланаКампаний | `РегламентныеОперации.ВыполнениеПланаКампаний` |
| МониторингАктивностиПроцессовWindows | (см. `ScheduledJobs/МониторингАктивностиПроцессовWindows.xml`) |

## Общие команды

| Имя | Модуль |
|-----|--------|
| СпланироватьКампанию | `CommonCommands/СпланироватьКампанию/Ext/CommandModule.bsl` |
| ОбновитьКлассификаторы | `CommonCommands/ОбновитьКлассификаторы/Ext/CommandModule.bsl` |
| СоздатьКампанию | `CommonCommands/СоздатьКампанию/Ext/CommandModule.bsl` |

## Константы и общие формы

- Константа: `Constants/ВыполнениеПланаКампанийВручную.xml`
- Общая форма: `CommonForms/ВыполнениеПланаКампанийВручную` → `CommonForms/ВыполнениеПланаКампанийВручную/Ext/Form/Module.bsl`

## Справочники

| Имя | ObjectModule | Формы (модули форм) |
|-----|--------------|---------------------|
| ИнформационныеБазы | `Catalogs/ИнформационныеБазы/Ext/ObjectModule.bsl` | ФормаЭлемента, ФормаСписка |
| СерверыПредприятия | — | ФормаЭлемента |
| Хранилища | — | ФормаЭлемента |
| Кампании | — | ФормаЭлемента |
| КомандыСценариев | — | ФормаЭлемента |
| РасширенияКонфигураций | — | ФормаЭлемента |
| Конфигурации | — | ФормаЭлемента |
| ВерсииКонфигураций | `Catalogs/ВерсииКонфигураций/Ext/ObjectModule.bsl` | ФормаЭлемента |
| НастройкиПодсистем | — | ФормаЭлемента |

Пути к модулям форм: `Catalogs/<Имя>/Forms/<ИмяФормы>/Ext/Form/Module.bsl`.

## Перечисления

- `Enums/ВидыКомандСценариев.xml` — виды шагов сценария (кампании).
- `Enums/ВидыОбработчиковКоманд.xml` — где выполняется команда (СерверMSSQL, Конфигуратор, RAS, Windows, …).

## Определяемые типы

- `DefinedTypes/ЗначениеПараметра.xml`

## Обработки

| Имя | Модуль объекта | Форма |
|-----|----------------|-------|
| Проводник | — | `DataProcessors/Проводник/Forms/Форма/Ext/Form/Module.bsl` |
| ИнъекцияGiveMeYourVersion | `.../Ext/ObjectModule.bsl` | — |
| ИнъекцияTakeAnExtension | да | — |
| ИнъекцияGiveMeAnExtension | да | — |
| ИнъекцияYouAreLegal | да | — |
| ИнъекцияUpdateImmediately | да | — |
| ИнъекцияGetClassifiers | да | `Forms/Форма/Ext/Form/Module.bsl` |
| ИнъекцияExecuteBody | да | — |

Базовый путь: `DataProcessors/<Имя>/`.

## Регистры сведений

| Имя | Модули |
|-----|--------|
| ИнформационныеБазыПараметрыКластера | — |
| ПланированиеКампаний | `InformationRegisters/ПланированиеКампаний/Ext/RecordSetModule.bsl`; формы: ФормаЗаписи, ФормаСписка |
| ИнформационныеБазыСеансы | — |
| КонтрольФайловПротоколов | — |

## Общие макеты

`CommonTemplates/`: `СтандартныйФайлInjectionPortMount`, `default_vrd`, `web_config`, `БиблиотекаКлассовБазовый`, `БиблиотекаКлассовУправляемаяФорма`, `БиблиотекаКлассовУправляемаяФормаКласса`, `БиблиотекаКлассовАгент`.

## Роли и интерфейс

- Роль: `Roles/ПолныеПрава`
- Группы команд: `CommandGroups/` — Кампании, Справочники, Служебные, Настройки
- Стиль: `Styles/Темный`; элементы стиля: `StyleItems/` (Красненький, Желтенький, …)

## Полный список файлов модулей BSL (41)

```
CommonCommands/ОбновитьКлассификаторы/Ext/CommandModule.bsl
CommonCommands/СоздатьКампанию/Ext/CommandModule.bsl
CommonCommands/СпланироватьКампанию/Ext/CommandModule.bsl
CommonForms/ВыполнениеПланаКампанийВручную/Ext/Form/Module.bsl
CommonModules/Диспетчеры/Ext/Module.bsl
CommonModules/Задания/Ext/Module.bsl
CommonModules/КонтрольныйЦентр/Ext/Module.bsl
CommonModules/КонтрольныйЦентрГлобальныйМодуль/Ext/Module.bsl
CommonModules/КонтрольныйЦентрКлиент/Ext/Module.bsl
CommonModules/КонтрольныйЦентрСлужебные/Ext/Module.bsl
CommonModules/ООПВызовСервера/Ext/Module.bsl
CommonModules/ООПСлужебный/Ext/Module.bsl
CommonModules/РегламентныеОперации/Ext/Module.bsl
CommonModules/СтандартныеПараметры/Ext/Module.bsl
Catalogs/ВерсииКонфигураций/Ext/ObjectModule.bsl
Catalogs/ВерсииКонфигураций/Forms/ФормаЭлемента/Ext/Form/Module.bsl
Catalogs/ИнформационныеБазы/Ext/ObjectModule.bsl
Catalogs/ИнформационныеБазы/Forms/ФормаСписка/Ext/Form/Module.bsl
Catalogs/ИнформационныеБазы/Forms/ФормаЭлемента/Ext/Form/Module.bsl
Catalogs/Кампании/Forms/ФормаЭлемента/Ext/Form/Module.bsl
Catalogs/КомандыСценариев/Forms/ФормаЭлемента/Ext/Form/Module.bsl
Catalogs/Конфигурации/Forms/ФормаЭлемента/Ext/Form/Module.bsl
Catalogs/НастройкиПодсистем/Forms/ФормаЭлемента/Ext/Form/Module.bsl
Catalogs/РасширенияКонфигураций/Forms/ФормаЭлемента/Ext/Form/Module.bsl
Catalogs/СерверыПредприятия/Forms/ФормаЭлемента/Ext/Form/Module.bsl
Catalogs/Хранилища/Forms/ФормаЭлемента/Ext/Form/Module.bsl
DataProcessors/ИнъекцияExecuteBody/Ext/ObjectModule.bsl
DataProcessors/ИнъекцияGetClassifiers/Ext/ObjectModule.bsl
DataProcessors/ИнъекцияGetClassifiers/Forms/Форма/Ext/Form/Module.bsl
DataProcessors/ИнъекцияGiveMeAnExtension/Ext/ObjectModule.bsl
DataProcessors/ИнъекцияGiveMeYourVersion/Ext/ObjectModule.bsl
DataProcessors/ИнъекцияTakeAnExtension/Ext/ObjectModule.bsl
DataProcessors/ИнъекцияUpdateImmediately/Ext/ObjectModule.bsl
DataProcessors/ИнъекцияYouAreLegal/Ext/ObjectModule.bsl
DataProcessors/Проводник/Forms/Форма/Ext/Form/Module.bsl
Ext/ManagedApplicationModule.bsl
HTTPServices/agentsInterface/Ext/Module.bsl
HTTPServices/repository/Ext/Module.bsl
InformationRegisters/ПланированиеКампаний/Ext/RecordSetModule.bsl
InformationRegisters/ПланированиеКампаний/Forms/ФормаЗаписи/Ext/Form/Module.bsl
InformationRegisters/ПланированиеКампаний/Forms/ФормаСписка/Ext/Form/Module.bsl
```

## Поиск в IDE

- По **имени метаданных** — столбцы «Имя» в таблицах выше.
- По **коду** — `@` + имя процедуры/функции в `*.bsl` или текст запроса в кавычках в `КонтрольныйЦентр`, `РегламентныеОперации`, `Задания`.

При добавлении объектов обновите этот файл или перегенерируйте разделы по `Configuration.xml` и списку `**/*.bsl`.
