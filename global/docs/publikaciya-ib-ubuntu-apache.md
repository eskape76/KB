# Публикация ИБ 1С на Ubuntu (Apache, Parallels VM)

Образец: уже работает **`v8_SelfStorage_Attached`** → `http://10.211.55.4/v8_SelfStorage_Attached/`.

Ниже — такая же схема для **`hhhrm_31_karasev`** (и любой серверной базы на `ubuntu:1541`).

---

## Что уже есть на VM

| Компонент | Путь / версия |
|-----------|----------------|
| Apache | 2.4, `systemctl active` |
| Модуль 1С | `wsap24.so` в `/opt/1cv8/arm64/8.3.27.2074/` |
| webinst | `/opt/1cv8/arm64/8.3.27.2074/webinst` |
| Пример публикации | `/var/www/v8_SelfStorage_Attached/`, alias в `/etc/apache2/apache2.conf` |

Фрагмент Apache (добавляет **webinst**):

```apache
Alias "/v8_SelfStorage_Attached" "/var/www/v8_SelfStorage_Attached/"
<Directory "/var/www/v8_SelfStorage_Attached/">
    AllowOverride All
    Options None
    Require all granted
    SetHandler 1c-application
    ManagedApplicationDescriptor "/var/www/v8_SelfStorage_Attached/default.vrd"
</Directory>
```

---

## default.vrd: HTTP-сервисы конфигурации и расширений

По [документации 8.3.27](https://kb.1ci.com/1C_Enterprise_Platform/Guides/Administrator_Guides/1C_Enterprise_8.3.27_Administrator_Guide/Appendix_3._Description_and_location_of_internal_files/3.21._default.vrd/3.21.4.__httpServices_/):

| Атрибут | По умолчанию | Смысл |
|---------|--------------|--------|
| `publishByDefault` | **true** (если атрибут не задан) | HTTP-сервисы **основной конфигурации** |
| `publishExtensionsByDefault` | **false** | HTTP-сервисы **расширений** (в т.ч. `connectorapi`) |

Для **connectorapi** (расширение Коннектор) нужно явно:

```xml
<httpServices publishByDefault="true" publishExtensionsByDefault="true"/>
```

Минимальный `default.vrd` для **hhhrm_31_karasev** (в репозитории `v8_SelfStorage_Acc/default.hhhrm_31_karasev.vrd`):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<point xmlns="http://v8.1c.ru/8.2/virtual-resource-system"
		xmlns:xs="http://www.w3.org/2001/XMLSchema"
		xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
		base="/hhhrm_31_karasev"
		ib="Srvr=&quot;ubuntu:1541&quot;;Ref=&quot;hhhrm_31_karasev&quot;;Usr=&quot;&lt;пользователь 1С&gt;&quot;;Pwd=&quot;&lt;пароль&gt;&quot;;">
	<httpServices publishByDefault="true" publishExtensionsByDefault="true"/>
</point>
```

У **SelfStorage** в `default.vrd` заданы оба флага HTTP-сервисов и учётная запись в атрибуте `ib`.

---

## Учётная запись 1С в `default.vrd` (VM, connectorapi)

На **локальной виртуалке** (Parallels, Apache) для работы публикации и **connectorapi** логин и пароль пользователя 1С **зашиваются в `default.vrd`** — в атрибут `ib` элемента `<point>`:

```text
ib="Srvr=&quot;ubuntu:1541&quot;;Ref=&quot;&lt;имя_ИБ&gt;&quot;;Usr=&quot;&lt;пользователь 1С&gt;&quot;;Pwd=&quot;&lt;пароль&gt;&quot;;"
```

Это **не** HTTP Basic веб-сервера и **не** токен в URL (`?token=…` для коннектора — отдельно). Без `Usr`/`Pwd` в vrd кластер может не открыть сеанс для HTTP-сервисов.

| Где лежит | Пример |
|-----------|--------|
| Каталог публикации на VM | `/var/www/&lt;wsdir&gt;/default.vrd` |
| Шаблон в репозитории (локально) | `v8_SelfStorage_Acc/default.vrd`, `default.hhhrm_31_karasev.vrd` |

**Для агента:** если пользователь просит **опубликовать connectorapi на виртуалке** (новая ИБ или донастройка публикации) — предложить **явно прописать `Usr` и `Pwd` в vrd-файл** (уточнить имя пользователя 1С в этой базе; в ЗУП часто полное ФИО, в SelfStorage — «Карасев Евгений Сергеевич»). После правки vrd: скопировать на VM и `sudo systemctl reload apache2`.

Пароли в **git** и в открытых markdown-примерах knowledgebase не дублировать; рабочие vrd — только на диске / в каталоге публикации VM.

---

## Публикация hhhrm_31_karasev (шаги)

**Статус (2026-05):** на VM опубликовано — `/var/www/hhhrm_31_karasev/`, HTTP корня **200**, `connectorapi/execquery?token=cursor` отвечает **200**.

### 1. Файл `default.vrd` — только с Mac

Шаблон: `~/Documents/Cursor/v8_SelfStorage_Acc/default.hhhrm_31_karasev.vrd`.

На Ubuntu в `~` файла **нет** (`cp: cannot stat` — нормально). Сначала **scp**:

```bash
scp ~/Documents/Cursor/v8_SelfStorage_Acc/default.hhhrm_31_karasev.vrd \
  ubuntu:/home/parallels/default.hhhrm_31_karasev.vrd
```

### 2. webinst (создаёт каталог и Apache alias)

На Ubuntu:

```bash
sudo /opt/1cv8/arm64/8.3.27.2074/webinst -apache24 \
  -wsdir hhhrm_31_karasev \
  -dir /var/www/hhhrm_31_karasev \
  -connstr 'Srvr="ubuntu:1541";Ref="hhhrm_31_karasev";'
```

Ожидаемо: `Publication successful`.

### 3. Подменить default.vrd и reload

```bash
sudo cp /home/parallels/default.hhhrm_31_karasev.vrd /var/www/hhhrm_31_karasev/default.vrd
sudo chown www-data:www-data /var/www/hhhrm_31_karasev/default.vrd
sudo systemctl reload apache2
```

Альтернатива: скрипт `v8_SelfStorage_Acc/scripts/ubuntu_publish_hhhrm_31_karasev.sh` (если каталог репо доступен на VM).

### 4. Проверка HTTP

```bash
curl -s -o /dev/null -w '%{http_code}\n' 'http://10.211.55.4/hhhrm_31_karasev/'
```

### 5. connectorapi

```bash
curl -s 'http://10.211.55.4/hhhrm_31_karasev/hs/connectorapi/execquery?token=cursor' \
  -H 'Content-Type: application/json' \
  -d '{"query":"выбрать первые 1 1 Поле"}'
```

С Mac, профиль `hhhrm_vm` (**без** HTTP Basic office — иначе **401**):

```bash
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 scripts/connectorapi_1c.py --profile hhhrm_vm query 'выбрать первые 1 1 Поле'
```

Ответ `code: 200` без `response.CSV` — публикация ок; для CSV нужны правила коннектора в ИБ (участник `cursor`, сценарий external / `procExecQuery` — как SelfStorage).

---

## Предусловия в информационной базе

1. Кластер **ubuntu:1541**, ИБ **hhhrm_31_karasev** запущена.
2. Подключено расширение с HTTP-сервисом **КоннекторAPI** (`connector_extension`).
3. В коннекторе: участник с токеном, правило API (`RelativeURL` = `/execquery`, HTTP POST) — аналогично **SelfStorage** / office.

Без правил коннектора ответ: `API rules not found for token '…'`.

---

## Удаление / переименование публикации

```bash
sudo /opt/1cv8/arm64/8.3.27.2074/webinst -apache24 -delete \
  -wsdir hhhrm_31_karasev \
  -dir /var/www/hhhrm_31_karasev \
  -connstr 'Srvr="ubuntu:1541";Ref="hhhrm_31_karasev";'
```

---

См. также: [lokalnaya-virtualka.md](./lokalnaya-virtualka.md), [connectorapi-endpoints.md](./connectorapi-endpoints.md).
