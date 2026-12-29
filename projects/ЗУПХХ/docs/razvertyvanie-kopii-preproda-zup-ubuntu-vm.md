---
title: Развёртывание копии препрода ЗУП из `.dt` на Ubuntu VM
tags:
- 1с
- зуп
- ubuntu-vm
- кластер-1с
- конфигуратор-cli
- postgresql
- connectorapi
- коннектор
- edp
- публикация-1с
visibility: private
---

# Развёртывание копии препрода ЗУП из `.dt` на Ubuntu VM

Порядок, по которому 28–29.12.2026 развернули копию препрода ЗУП ХХ `hhhrm_31_preprod_20261228` из `preprod_hhhrm.31_20261228.dt` и довели её до проведения документов. Каждый раздел самодостаточен: его можно взять отдельно.

Связанные статьи: `global/docs/lokalnaya-virtualka.md`, `global/docs/vosstanovlenie-ib-iz-dt-ubuntu-vm.md`, `global/docs/publikaciya-ib-ubuntu-apache.md`, `global/docs/vygruzka-konfiguracii-v-fayly-ubuntu-vm.md`, `global/docs/zup-uzbekistan-hhrm-uz-ekarasev.md`, `global/docs/connectorapi/bsl-patterns.md`.

## 1. Порядок шагов развёртывания копии препрода

1. Проверить `.dt` и оценить место (раздел 4).
2. Согласовать с владельцем имя новой ИБ.
3. При нехватке места добавить отдельный диск VM (раздел 5) и tablespace (раздел 6).
4. Создать пустую ИБ через `ibcmd` и восстановить `.dt` (раздел 7).
5. Зарегистрировать ИБ в кластере с запретом регламентных заданий (раздел 8).
6. Найти администратора ИБ (раздел 9).
7. Опубликовать по HTTP (раздел 10) и добавить в список запуска (раздел 11).
8. Выгрузить конфигурацию в файлы проекта (раздел 12).
9. Отключить копию от хранилища конфигурации (раздел 14).
10. Включить connectorapi (раздел 15).
11. Оценить и очистить сессии и пакеты коннектора (раздел 16).
12. Подлить Linux-исправления коннектора (раздел 17) и `NoEncryption` (раздел 18).
13. Исправить `SessionStorage` и `encryptionTool` (раздел 19).
14. Проверить проведение документа с откатом (раздел 20).

## 2. Окружение Ubuntu VM и ограничения

| Параметр | Значение |
|---|---|
| VM Parallels | `Ubuntu 22`, IP `10.211.55.4`, SSH-алиас `ubuntu`, пользователь `parallels` |
| Платформа кластера | `/opt/1cv8/arm64/8.5.1.1302/` |
| Кластер | `ba6ad05a-a1cb-4930-8ac4-4118553508d7`, RAS `localhost:1545` |
| PostgreSQL | 16, данные `/var/lib/postgresql/16/main` на `/dev/sdb1` |
| Системный диск | `/dev/sda` (`hdd0`), лицензии `/var/1C/licenses` |
| Загрузки Яндекса | Mac `~/Yandex.Disk.localized/Загрузки/`, VM `/media/psf/Yandex.Disk.Downloads/` |
| Проекты | Mac `~/Documents/Cursor/`, VM `/media/psf/Documents/Cursor/` |

Ограничения:

- Системный диск `sda`/`hdd0` не трогать: слетит лицензия сервера 1С.
- `.dt` читать прямо с шары, на системный диск не копировать.
- Пароли в документы и git не записывать.
- Рабочие базы (`hhhrm_31_karasev`, `hhrm_uz_ekarasev`) и их выгрузки (`hrm_dev`, `hrm_dev_uz`) не менять.
- Перед `ibcmd`, `rac`, `1cv8` выставлять `LANG=ru_RU.UTF-8`.

## 3. Доступы: PostgreSQL, root и пароль 1С

- SQL без пароля: `sudo -n -u postgres /usr/bin/psql -d <ИБ>`. Остальной `sudo` требует пароль.
- Root-команды на VM: `prlctl exec "Ubuntu 22" <команда>`. Кавычки внутри `bash -lc '...'` теряются, поэтому сложные действия класть в файл-скрипт и запускать `prlctl exec "Ubuntu 22" bash /путь/скрипт.sh`.
- Пароль `postgres` для `ibcmd` и `rac` взять у владельца. На время работ держать в файле с правами 600 и удалить после.
- Пароль администратора 1С ЗУП ХХ лежит в `~/Documents/Cursor/v8_SelfStorage_Acc/default.hhhrm_31_karasev.vrd`.

Чтение пароля 1С из vrd на VM:

```bash
VRD=/media/psf/Documents/Cursor/v8_SelfStorage_Acc/default.hhhrm_31_karasev.vrd
IB_PWD=$(python3 -c 'import html,re,sys,xml.etree.ElementTree as ET;ib=html.unescape(ET.parse(sys.argv[1]).getroot().get("ib",""));print(re.search(r"Pwd=\"([^\"]*)\"",ib).group(1))' "$VRD")
```

## 4. Проверка `.dt` и оценка места

```bash
F=~/Yandex.Disk.localized/Загрузки/<файл>.dt
stat -f "size=%z blocks=%b mtime=%Sm" "$F"; sleep 8; stat -f "size=%z" "$F"
head -c 8 "$F"; echo
ssh ubuntu 'df -h / /var/lib/postgresql/16/main /var/lib/postgresql/16/hhhrm_preprod'
ssh ubuntu "sudo -n -u postgres /usr/bin/psql -Atc \"select datname, pg_size_pretty(pg_database_size(datname)) from pg_database where not datistemplate order by pg_database_size(datname) desc;\""
```

Успех: заголовок `1CIBDmpF`, размер не меняется, файл виден на VM в `/media/psf/Yandex.Disk.Downloads/`.

Ориентиры размера после восстановления:

| `.dt` | Размер `.dt` | База после восстановления |
|---|---|---|
| `preprod_hhhrm.31_20260714.dt` | 14,4 ГБ | ~80 ГБ |
| `preprod_hhhrm.31_20261228.dt` | 16,4 ГБ | 100 ГБ, после очистки коннектора 40 ГБ |
| `zup_uz_20261202.dt` | 613 МБ | ~1,1 ГБ |

## 5. Отдельный диск VM под копию

Расширить существующий диск нельзя, пока у VM есть снапшоты. Рабочий путь: добавить новый расширяемый диск.

```bash
prlctl set "Ubuntu 22" --device-add hdd --size 122880 --iface sata --image "/Users/eskape/Parallels/Ubuntu 22.pvm/Ubuntu 22-<метка>.hdd"
prlctl stop "Ubuntu 22"
prlctl start "Ubuntu 22"
ssh ubuntu 'lsblk -o NAME,SIZE,TYPE,MODEL,MOUNTPOINT | grep -v loop'
```

- `prlctl restart` диск не подключил, помогли полные `stop` и `start`.
- `prlctl` может и дальше показывать `state=disconnected`, ориентироваться на `lsblk` в госте.
- Новый диск опознавать по размеру и `MODEL` (начало имени образа).

Разметка и монтирование скриптом от root через `prlctl exec`:

```bash
#!/bin/bash
set -euo pipefail
D=/dev/sdX
MNT=/var/lib/postgresql/16/<метка>
lsblk -ndo MODEL $D | grep -q <часть имени образа>
if lsblk -n $D | grep -q part; then echo "на $D уже есть разделы"; exit 2; fi
parted $D --script mklabel gpt
parted $D --script mkpart primary ext4 1MiB 100%
udevadm settle
mkfs.ext4 -F -L <метка до 16 символов> ${D}1
UUID=$(blkid -s UUID -o value ${D}1)
mkdir -p $MNT
echo "UUID=$UUID $MNT ext4 defaults,nofail 0 2" >> /etc/fstab
mount $MNT
chown postgres:postgres $MNT; chmod 755 $MNT
mkdir -p $MNT/pg_ts $MNT/work
chown postgres:postgres $MNT/pg_ts; chmod 700 $MNT/pg_ts
chown parallels:parallels $MNT/work; chmod 755 $MNT/work
```

Для ЗУП ХХ так создан `/dev/sdd1` 120 ГБ, смонтирован в `/var/lib/postgresql/16/hhhrm_preprod`.

## 6. Tablespace PostgreSQL для копии

Tablespace размещать в отдельном подкаталоге `pg_ts`, рабочие файлы держать в `work`.

```bash
ssh ubuntu "sudo -n -u postgres /usr/bin/psql -v ON_ERROR_STOP=1 -c \"CREATE TABLESPACE ts_<метка> OWNER postgres LOCATION '/var/lib/postgresql/16/<метка>/pg_ts';\""
```

Уже есть `ts_hhhrm_preprod` на `/var/lib/postgresql/16/hhhrm_preprod/pg_ts`. Небольшую копию можно положить в него же, если хватает места.

## 7. Восстановление `.dt` в новую ИБ

Пустую базу создавать средствами 1С. База, созданная обычным `CREATE DATABASE`, даёт ошибку `DATABASE не пригоден для использования`.

```bash
export LANG=ru_RU.UTF-8
IBCMD=/opt/1cv8/arm64/8.5.1.1302/ibcmd
IB=<имя_ИБ>
WORK=<рабочий каталог>
export TMPDIR=$WORK TMP=$WORK
DB=(--dbms=PostgreSQL --db-server=localhost --db-name=$IB --db-user=postgres --db-pwd="$PG_PWD")

$IBCMD infobase create "${DB[@]}" --locale=ru_RU --create-database --force
sudo -n -u postgres /usr/bin/psql -v ON_ERROR_STOP=1 -c "ALTER DATABASE $IB SET TABLESPACE ts_<метка>;"
$IBCMD infobase restore "${DB[@]}" --force /media/psf/Yandex.Disk.Downloads/<файл>.dt > $WORK/restore.log 2>&1
echo EXIT=$?
```

- `ALTER DATABASE` нужен только при размещении на отдельном tablespace.
- Для пустой ИБ `restore` идёт без `--user`.
- Успех: `Загрузка информационной базы успешно завершена`, `EXIT=0`. Для 16 ГБ `.dt` ушло около 22 минут.

Проверка:

```bash
sudo -n -u postgres /usr/bin/psql -Atc "select d.datname, t.spcname, pg_size_pretty(pg_database_size(d.datname)) from pg_database d join pg_tablespace t on t.oid=d.dattablespace where d.datname='$IB';"
sudo -n -u postgres /usr/bin/psql -d $IB -Atc "select count(*) from v8users;"
```

## 8. Регистрация ИБ в кластере с запретом регламентов

```bash
export LANG=ru_RU.UTF-8
RAC=/opt/1cv8/arm64/8.5.1.1302/rac
C=ba6ad05a-a1cb-4930-8ac4-4118553508d7
$RAC localhost:1545 infobase create --cluster=$C --name=$IB --descr="Копия препрода <файл>" \
  --dbms=PostgreSQL --db-server=localhost --db-name=$IB --db-user=postgres --db-pwd="$PG_PWD" \
  --locale=ru_RU --license-distribution=allow --scheduled-jobs-deny=on
$RAC localhost:1545 infobase summary list --cluster=$C | grep -B1 -A1 $IB
```

Без `--create-database`: база в PostgreSQL уже существует. Проверить флаг после того, как найден администратор:

```bash
$RAC localhost:1545 infobase info --cluster=$C --infobase=<uuid> --infobase-user="$IB_USER" --infobase-pwd="$IB_PWD" | grep -E '^name|scheduled-jobs-deny'
```

## 9. Поиск администратора в копии препрода

Логин в копии может отличаться от рабочей базы. В препроде ЗУП ХХ не было `Карасев Евгений`, подошёл `\\pyn\e.karasev` с тем же паролем.

```bash
sudo -n -u postgres /usr/bin/psql -d $IB -c "select name, eauth from v8users where admrole order by eauth desc, name;"
```

Проверять логин через `rac infobase info` (раздел 8). При ошибке ответ `Недостаточно прав пользователя на информационную базу`. Обратные слэши в логине передавать в одинарных кавычках: `'\\pyn\e.karasev'`.

## 10. HTTP-публикация копии

```bash
prlctl exec "Ubuntu 22" /opt/1cv8/arm64/8.5.1.1302/webinst -apache24 -wsdir $IB -dir /var/www/$IB -connstr "Srvr=\"ubuntu:1541\";Ref=\"$IB\";"
```

Затем заменить `/var/www/$IB/default.vrd` на вариант без логина и пароля:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<point xmlns="http://v8.1c.ru/8.2/virtual-resource-system"
		xmlns:xs="http://www.w3.org/2001/XMLSchema"
		xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
		base="/<ИБ>"
		ib="Srvr=&quot;ubuntu:1541&quot;;Ref=&quot;<ИБ>&quot;;">
	<httpServices publishByDefault="true" publishExtensionsByDefault="true"/>
</point>
```

```bash
prlctl exec "Ubuntu 22" cp /home/parallels/default.$IB.vrd /var/www/$IB/default.vrd
prlctl exec "Ubuntu 22" chown www-data:www-data /var/www/$IB/default.vrd
prlctl exec "Ubuntu 22" apache2ctl configtest
prlctl exec "Ubuntu 22" systemctl reload apache2
curl -s -o /dev/null -w "%{http_code}\n" http://10.211.55.4/$IB/
```

Успех: `Syntax OK` и HTTP 200. Предупреждение `_1cws_module is already loaded` безвредно.

## 11. Запись в списке запуска 1С на Ubuntu

Дописать в `/home/parallels/.1C/1cestart/ibases.v8i`, сохранив BOM и переводы строк:

```ini
[<ИБ>]
Connect=Srvr="localhost";Ref="<ИБ>";
ID=<новый uuid>
OrderInList=<больше максимума>
Folder=/
OrderInTree=<больше максимума>
External=0
ClientConnectionSpeed=Normal
App=Auto
WA=1
DefaultVersion=8.5.1.1302
AppArch=x86_64
```

## 12. Выгрузка конфигурации копии в файлы проекта

Без графической сессии `1cv8 DESIGNER` падает с `Unable to initialize GTK+`. Выгружать через `ibcmd`:

```bash
export LANG=ru_RU.UTF-8
STAGE=<рабочий каталог>/export; DATA=<рабочий каталог>/ibcmd
mkdir -p $STAGE $DATA
/opt/1cv8/arm64/8.5.1.1302/ibcmd config export --dbms=PostgreSQL --db-server=localhost --db-name=$IB \
  --db-user=postgres --db-pwd="$PG_PWD" --data=$DATA --user="$IB_USER" --password="$IB_PWD" $STAGE
```

Перенос на Mac и очистка:

```bash
mkdir -p ~/Documents/Cursor/ЗУПХХ/<папка>
ssh ubuntu "tar -C $STAGE -cf - ." | tar -xf - -C ~/Documents/Cursor/ЗУПХХ/<папка>
ssh ubuntu "find $STAGE -type f | wc -l"; find ~/Documents/Cursor/ЗУПХХ/<папка> -type f | wc -l
ssh ubuntu "rm -rf $STAGE $DATA"
```

Успех: число файлов совпало, есть `Configuration.xml` и `ConfigDumpInfo.xml`. Для ЗУП ХХ выгрузка заняла около 20 секунд и 2,4 ГБ. При сравнении с `hrm_dev` нормализовать имена файлов в NFC.

## 13. Запуск конфигуратора на VM без рабочего стола

Временный Xvfb распаковывается без установки в систему:

```bash
mkdir -p /tmp/xvfb && cd /tmp/xvfb
apt-get download xvfb
dpkg -x xvfb_*.deb root
ldd root/usr/bin/Xvfb | grep 'not found' || echo deps_ok
```

Обёртка `des.sh`:

```bash
#!/bin/bash
export DISPLAY=:99 LANG=ru_RU.UTF-8
W=<рабочий каталог>
IB=<ИБ>
IB_USER='<логин>'
# IB_PWD из vrd, см. раздел 3
/tmp/xvfb/root/usr/bin/Xvfb :99 -screen 0 1280x1024x24 -nolisten tcp > /tmp/xvfb/log 2>&1 &
X=$!
sleep 1
rm -f $W/des.log
timeout 1200 /opt/1cv8/arm64/8.5.1.1302/1cv8 DESIGNER /S"ubuntu:1541/$IB" /N"$IB_USER" /P"$IB_PWD" \
  /DisableStartupMessages /DisableStartupDialogs "$@" /Out $W/des.log
echo exit=$?
cat $W/des.log
kill $X
```

Конфигуратор на Mac не подходит: там нет лицензии.

## 14. Отключение копии от хранилища конфигурации

Копия прода приходит привязанной к хранилищу заказчика, и частичная загрузка в неё не проходит. Отключать в любом случае:

```bash
bash $W/des.sh /ConfigurationRepositoryUnbindCfg -force
```

## 15. Включение connectorapi в копии

В копии нет правила `external remote exchange`, и запрос возвращает `API rules not found for token 'cursor'`. Правило и двух участников (`external`, `local base`) копируют из рабочей базы той же конфигурации через SQL.

Условие: имена таблиц и колонок в обеих базах совпадают.

```bash
q="select table_name||'.'||column_name||':'||udt_name from information_schema.columns where table_name like '_reference<N>%' order by 1"
diff <(sudo -n -u postgres /usr/bin/psql -d <рабочая> -Atc "$q") <(sudo -n -u postgres /usr/bin/psql -d <копия> -Atc "$q") && echo schema_same
```

Таблицы ЗУП ХХ (карта `docs/pg_storage_map_hhhrm_31_tables.tsv` и `docs/pg_storage_map_hhhrm_31_fields.tsv`):

| Объект | Таблица |
|---|---|
| `КоннекторПравила` | `_reference130038` |
| `КоннекторПравила.Сценарий` | `_reference130038_vt132490` |
| `КоннекторПравила.Параметры` | `_reference130038_vt132496` (`_fld132498` Имя, `_fld132499` Значение) |
| `КоннекторУчастники` | `_reference130040` |
| `КоннекторУчастники.Токены` | `_reference130040_vt132501` |
| `КоннекторУчастники.Параметры` | `_reference130040_vt132507` |
| `КоннекторГруппыУчастников` | `_reference130035` |
| `КоннекторГруппыУчастников.Параметры` | `_reference130035_vt132453` |

Копирование строк:

```bash
cp_rows() {
  sudo -n -u postgres /usr/bin/psql -d <рабочая> -v ON_ERROR_STOP=1 -qc "copy (select * from $1 where $2) to stdout" | \
  sudo -n -u postgres /usr/bin/psql -d <копия> -v ON_ERROR_STOP=1 -qc "copy $1 from stdin"
}
cp_rows _reference130040 "_idrref in ($A,$B)"
cp_rows _reference130040_vt132501 "_reference130040_idrref in ($A,$B)"
cp_rows _reference130040_vt132507 "_reference130040_idrref in ($A,$B)"
cp_rows _reference130038 "_idrref=$R"
cp_rows _reference130038_vt132490 "_reference130038_idrref=$R"
cp_rows _reference130038_vt132496 "_reference130038_idrref=$R"
```

После копирования сменить коды, чтобы не пересекались с существующими, и задать свой `SessionStorage`:

```sql
update _reference130038 set _code='900000001' where _idrref=$R;
update _reference130040 set _code=('9'||substr(_code::text,2))::mvarchar where _idrref in ($A,$B);
update _reference130038_vt132496 set _fld132499='/tmp/connector/<ИБ>/sessionStorage'
 where _reference130038_idrref=$R and _fld132498='SessionStorage';
```

Вызов с Mac:

```bash
env -u OFFICE_EKARASEV_PASSWORD CONNECTOR_HTTP_USER='<логин>' CONNECTOR_HTTP_PASSWORD="$IB_PWD" \
  python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py --timeout 1200 \
  --url "http://10.211.55.4/<ИБ>/hs/connectorapi/execquery?token=cursor" code-file ping.bsl
```

Проверочный `ping.bsl` и формат ответа:

```bsl
ОтветДанные = Новый Структура("code, reason, response", 200, "ok", Новый Структура("CSV", СтрокаСоединенияИнформационнойБазы()));
S.HTTPСервисОтвет.Заголовки.Вставить("Content-Type", "application/json; charset=utf-8");
S.HTTPСервисОтвет.УстановитьТелоИзСтроки(КоннекторJSON.ПолучитьJSONИзЗначения(ОтветДанные), КодировкаТекста.UTF8);
```

В `executeCode` нельзя `Функция`, `Процедура`, `Возврат`, `Продолжить`, `Прервать`.

## 16. Очистка сессий и пакетов коннектора

Имена таблиц для другой конфигурации получать через `ПолучитьСтруктуруХраненияБазыДанных(, Истина)` (пример `scripts/connectorapi_storage_structure_probe.bsl`). Для ЗУП ХХ:

```sql
select t, pg_size_pretty(pg_total_relation_size(t::regclass))
from unnest(array['_inforg132424','_reference130036','_reference130036_vt132477','_reference130036_vt132470']) t;
select pg_size_pretty(pg_database_size(current_database()));
truncate _inforg132424, _reference130036, _reference130036_vt132477, _reference130036_vt132470;
select pg_size_pretty(pg_database_size(current_database()));
```

| Таблица | Объект | Было в препроде ЗУП ХХ |
|---|---|---|
| `_inforg132424` | `КоннекторСессии` | 20 ГБ |
| `_reference130036` | `КоннекторПакеты` | 2,9 ГБ |
| `_reference130036_vt132477` | `КоннекторПакеты.Параметры` | 22 ГБ |
| `_reference130036_vt132470` | `КоннекторПакеты.ПротоколВыполненияСценария` | 16 ГБ |

`TRUNCATE` сразу освобождает место. `VACUUM FULL` после него почти ничего не добавляет: на 40 ГБ он шёл 7 минут, и база выросла на 133 МБ. Правила, участники и группы остаются.

## 17. Частичная загрузка Linux-исправлений коннектора

Без исправлений проведение падает на COM-объекте `msxml2.domdocument` в `КоннекторCore`. В препрод ЗУП ХХ из `hrm_dev` загрузили:

`КоннекторМодульKafka`, `КоннекторCore`, `КоннекторВложенныеФайлы`, `КоннекторСервер`, `КоннекторФорматBINARY`, `КоннекторФорматFILE`, `КоннекторФорматTEXT`, `КоннекторПодпискиНаСобытия`.

Перед заменой модуля целиком сравнить его с копией, игнорируя `\r`, и убедиться, что не затираются более новые правки копии. XML модуля брать из копии.

```bash
cd ~/Documents/Cursor/ЗУПХХ
L=/tmp/load; rm -rf $L; mkdir -p $L/CommonModules; : > $L/list.txt
for m in КоннекторCore КоннекторСервер; do
  mkdir -p $L/CommonModules/$m/Ext
  cp <копия>/CommonModules/$m.xml $L/CommonModules/
  cp <источник>/CommonModules/$m/Ext/Module.bsl $L/CommonModules/$m/Ext/
  printf "CommonModules/$m.xml\nCommonModules/$m/Ext/Module.bsl\n" >> $L/list.txt
done
COPYFILE_DISABLE=1 tar -C $L -cf - . | ssh ubuntu "mkdir -p $W/load && tar -C $W/load -xf -"
ssh ubuntu "bash $W/des.sh /LoadConfigFromFiles $W/load -listFile $W/load/list.txt -Format Hierarchical -partial /UpdateDBCfg -Server -Dynamic"
```

- В zsh список модулей перечислять явно: переменная без кавычек не разбивается по пробелам.
- Успех: `exit=0` и `Обновление конфигурации базы данных успешно завершено`.
- Проверка загруженного: `bash $W/des.sh /DumpConfigToFiles $W/check -listFile $W/chk.txt`, где в `chk.txt` строки вида `ОбщийМодуль.КоннекторCore`.

## 18. Перенос режима NoEncryption в ххИнтеграцияEDP

В исходном препроде `_ШифрованиеИнструмент` принимает только `OpenSSL` и `PowerShell`, а любое другое значение заменяет на `OpenSSL`. Режимы `NoEncryption` и `Random` добавлены по OCS-17217.

Переносить только два блока EXTCODE от `17.12.2026 00:55:56` из `hrm_dev/CommonModules/ххИнтеграцияEDP/Ext/Module.bsl`, сохраняя исходные штампы:

1. Строку `ШифрованиеИнструменты = СтрРазделить(...)` внутри `_ШифрованиеИнструмент` заменить блоком с `"OpenSSL, PowerShell, Random, NoEncryption"`.
2. После `_PowerShell_РасшифроватьAES256` вставить блок с `_Random_ЗашифроватьAES256`, `_Random_РасшифроватьAES256`, `_NoEncryption_ЗашифроватьAES256`, `_NoEncryption_РасшифроватьAES256`.

Править копию модуля препрода, сохраняя его переводы строк, и загружать как в разделе 17.

## 19. Настройка SessionStorage и encryptionTool

В копии `SessionStorage` указывает на Windows-путь вроде `D:\Connector\sessionStorageZupHH`. Заменить на `/tmp/connector/<ИБ>/sessionStorage` во всех местах: группа `EDP.LocalBase`, участники (в ЗУП ХХ ещё `S3` и `Участник заказ справок`). Имя параметра встречается в разном регистре.

В правилах `EDP.Entities.Registration` и `EDP.Kafka.ProcessPackages` в `Сценарий.ПроизвольныйПараметр` заменить `encryptionTool="powerShell"` на `encryptionTool="NoEncryption"`.

```bsl
Путь = "/tmp/connector/<ИБ>/sessionStorage";
Гр   = Справочники.КоннекторГруппыУчастников.НайтиПоНаименованию("EDP.LocalBase", Истина).ПолучитьОбъект();
Гр.Параметры.Найти("SessionStorage", "Имя").Значение = Путь;
Гр.Записать();

Для Каждого ИмяП Из СтрРазделить("EDP.Entities.Registration;EDP.Kafka.ProcessPackages", ";") Цикл
	Пр = Справочники.КоннекторПравила.НайтиПоНаименованию(ИмяП, Истина).ПолучитьОбъект();
	Для Каждого Сц Из Пр.Сценарий Цикл
		Сц.ПроизвольныйПараметр = СтрЗаменить(Сц.ПроизвольныйПараметр, "encryptionTool=""powerShell""", "encryptionTool=""NoEncryption""");
	КонецЦикла;
	Пр.Записать();
КонецЦикла;
ОбновитьПовторноИспользуемыеЗначения();
```

`proxyHost` в `EDP.LocalBase` остаётся боевым. Перед проверкой убедиться, что этот хост с VM недоступен (`getent hosts <хост>`). Для тестов обмена с Kafka переключить его на локальный брокер.

## 20. Проверка проведения документа с откатом

```bsl
Док    = Ссылка.ПолучитьОбъект();
Начало = ТекущаяДатаСеанса() - 1;
НачатьТранзакцию();
Попытка
	Док.Записать(РежимЗаписиДокумента.Проведение);
	Запрос = Новый Запрос(
	"выбрать
	|
	|	Сс.code code
	|	, Сс.Длительность Длительность
	|	, Сс.reason reason
	|
	|из РегистрСведений.КоннекторСессии Сс
	|
	|где
	|	Сс.Дата >= &Начало");
	Запрос.УстановитьПараметр("Начало", Начало);
	// собрать строки результата
Исключение
	Статус = ПодробноеПредставлениеОшибки(ИнформацияОбОшибке());
КонецПопытки;
Если ТранзакцияАктивна() Тогда
	ОтменитьТранзакцию();
КонецЕсли;
```

Успех: документ проведён, все сессии `CreatePackageEDP` с кодом 200, после отката пакетов в базе нет. Первый прогон после обновления конфигурации заметно дольше (в ЗУП ХХ 27 с против 2 с), замерять по повторному.

## 21. Особенности для копии препрода ЗУП Узбекистан

- Дамп: `preprod_hhhrm.uz_20261229.dt`, около 700 МБ. Ожидаемый размер базы 1–2 ГБ, отдельный диск не обязателен.
- Рабочая база-образец `hhrm_uz_ekarasev`, выгрузка `hrm_dev_uz`. Linux-исправления коннектора и `NoEncryption` брать из `hrm_dev_uz`, а не из `hrm_dev`. См. `OCS-17217/NOTE-linux-connector-uz.md`.
- Имена таблиц PostgreSQL у УЗ другие. Карту ЗУП ХХ не использовать, получить свою через `ПолучитьСтруктуруХраненияБазыДанных`.
- Правило connectorapi копировать из `hhrm_uz_ekarasev`. Токен и профиль `hhrm_uz_vm` описаны в `global/docs/zup-uzbekistan-hhrm-uz-ekarasev.md`.
- В `hhrm_uz_ekarasev` администратор `Субботин Павел` с пустым паролем. В новой копии логин проверить заново по разделу 9.
- Наличие правил `EDP.Entities.Registration`, `EDP.Kafka.ProcessPackages` и группы `EDP.LocalBase` в копии УЗ проверить до настройки.
