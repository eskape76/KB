# «Загрузки» на Mac владельца

Когда владелец говорит **«в загрузках»**, **«у меня в загрузках»**, **«файл в Downloads»** — имеется в виду **одно из двух мест** (оба на Mac):

| Вариант | Путь на Mac | Путь на Ubuntu VM (Parallels) |
|---------|-------------|-------------------------------|
| Системные «Загрузки» | `~/Downloads/` | `/media/psf/Downloads/` |
| Яндекс.Диск «Загрузки» | `~/Yandex.Disk.localized/Загрузки/` | **`/media/psf/Yandex.Disk.Downloads/`** |

Шар `Yandex.Disk.Downloads` в Parallels настроен на `~/Yandex.Disk.localized/Загрузки` (отдельная общая папка, не через `/media/psf/Home`).

Примеры файлов на VM:

```bash
ssh ubuntu 'ls -lh /media/psf/Yandex.Disk.Downloads/*.dt'
# 1Cv8KC.dt, 1Cv8.dt и др.
```

## Практика для агента / admin

1. **Сначала искать** в обоих каталогах на Mac:
   ```bash
   ls -lh ~/Downloads/<имя_файла>
   ls -lh ~/Yandex.Disk.localized/Загрузки/<имя_файла>
   ```
2. На VM **сразу указывать прямой путь** к нужному шару, не искать по всему `/media/psf`:
   ```bash
   # Яндекс.Диск
   DT="/media/psf/Yandex.Disk.Downloads/1Cv8KC.dt"
   # системные Загрузки
   DT="/media/psf/Downloads/1Cv8.dt"
   ```
3. **Не делать** `find /media/psf -name ...` — обход всех общих папок (Home, iCloud, внешние диски) через `fuse.prl_fsd` сильно грузит CPU на Mac и VM.
4. Для `ibcmd restore` **читать `.dt` прямо с шара** (`/media/psf/Downloads/` или `/media/psf/Yandex.Disk.Downloads/`) — данные попадают в PostgreSQL на `/dev/sdb1`, системный диск не забивается. Копию в `/home/parallels/` **не делать** без необходимости; после restore временные копии **удалять**.
5. Копия на диск VM — только если `ibcmd` не читает файл с шара (симлинк, сбой FUSE); тогда `cp` в `/tmp/` или на раздел PostgreSQL, не оставлять в home.

Типовые выгрузки агента в системные Загрузки:

- УПД XML для Диадока — [vygruzka-upd-xml-edo-diadoc.md](./vygruzka-upd-xml-edo-diadoc.md)
- УФФ ПВС → CreateComplect → PDF счёт/УПД/детализация — [uff-pvs-createcomplect-detalizaciya.md](./uff-pvs-createcomplect-detalizaciya.md)
- PDF счёта — [vygruzka-schet-pdf-downloads.md](./vygruzka-schet-pdf-downloads.md)

Связано: [vosstanovlenie-ib-iz-dt-ubuntu-vm.md](./vosstanovlenie-ib-iz-dt-ubuntu-vm.md), [lokalnaya-virtualka.md](./lokalnaya-virtualka.md).
