# Реестр сканов Profalianza Caribe SRL

Источник: Telegram → Полина, 13.05.2026.  
Папка: `ProfalianzaCaribe/scans-polina-2026-05/`  
На каждой странице рядом: `page-NN.jpg` + `page-NN.ocr.txt` (Tesseract spa+eng).

Ориентир содержимого — перечень из **Recibo de documentos** (PDF1, стр. 1), дата акта: **15.04.2026**.

---

## PDF 1 — `RECIBO DE DOCUMENTOS.pdf` (23 стр.)

Путь: `01_recibo-de-documentos/`

| Стр. | Документ | Примечание / ключевые реквизиты |
|---:|---|---|
| **1** | **Recibo de documentos** | Расписка Nadezhda Karaseva о получении пакета у Licda. María del Carmen Santos Céspedes; перечень п. 1–11 |
| **2** | **Certificado de Nombre Comercial (ONAPI)** | PROFALIANZA CARIBE, reg. **905302**, concesión 22/12/2025, venc. 22/12/2035 |
| **3** | **Carta ONAPI** — envío de certificación | Сопроводительное письмо к certificado nombre comercial 905302 |
| **4** | **Poder de representación** (начало) | Evgenii + Nadezhda → María del Carmen Santos Céspedes; Cámara de Comercio + DGII / constitución + RNC |
| **5** | **Recibo BanReservas / Colegio Dominicano de Notarios** | Оплата нотариальных услуг (клиент: María del Carmen…), 28-01-26 |
| **6** | **Poder de representación** (нотариальное заверение / конец) | Notario Dr. Wilfredo Martínez Castillo, 02.01.2026; стикер Cámara: DOC=PODER DE REPRESENTACION, R.M. **29023PP**, 17/02/26 |
| **7–15** | **Estatutos Sociales** PROFALIANZA CARIBE S.R.L. | Capital RD$100,000; socios Evgenii / Nadezhda Karaseva; стр. 7 = титул/начало, 15 = финал + CERTIFICO |
| **16–18** | **Acta y Nómina de presencia — Asamblea General Constitutiva** | Дата ассамблеи **02.01.2026**; стр. 17 — resoluciones (estatutos, designación Gerente **Evgenii Karasev**, constitución); стр. 18 — подписи/печать (OCR почти пустой) |
| **19–20** | **Lista de Suscriptores y Estado de Pagos** | Evgenii 500 cuotas / Nadezhda 500; стр. 20 — оборот/стикер Cámara «LISTA DE LOS SUSCRIPTORES…», 17/02/26 |
| **21–23** | **Formulario de solicitud de Registro Mercantil** | Cámara Puerto Plata; denominación PROFALIANZA CARIBE SRL; solicitante через abogada Santos Céspedes |

### Соответствие пунктам Recibo (PDF1 стр. 1)

| № в Recibo | Что заявлено | Где в PDF1 |
|---:|---|---|
| 1 | Poder especial 11.12.2025 | **Не найден** отдельным блоком в этих двух PDF |
| 2 | Certificado Nombre Comercial ONAPI 22.12.2025 | стр. **2–3** |
| 3 | Poder de representación 02.01.2026 | стр. **4–6** |
| 4 | Estatutos registrados | стр. **7–15** |
| 5 | Acta y Nómina Asamblea | стр. **16–18** |
| 6 | Lista de Suscriptores | стр. **19–20** |
| 7 | Formulario solicitud Registro Mercantil | стр. **21–23** |
| 8 | Registro Mercantil No. **29023PP** | **→ PDF2** стр. 1–4 |
| 9 | Declaración Jurada registro RNC (копия) | **→ PDF2** стр. 5–8 |
| 10 | Acta de Inscripción Personas Jurídicas (RNC) | **→ PDF2** стр. 9–11 |
| 11 | Copias de pasaportes | **Не найдены** в этих двух PDF |

---

## PDF 2 — `Calle_Beller_#17_…Puerto_Plata….pdf` (11 стр.)

Путь: `02_calle-beller/`  
(имя файла = адрес Cámara de Comercio Puerto Plata)

| Стр. | Документ | Примечание / ключевые реквизиты |
|---:|---|---|
| **1–4** | **Certificado de Registro Mercantil** (SRL) | No. **29023PP**; emisión **17/02/2026**, venc. **17/02/2028**; Asamblea 02/01/2026; Gerente Evgenii Karasev (стр. 3); capital RD$100,000; nombre comercial 905302 (стр. 2) |
| **5–8** | **Declaración Jurada RC-02** — registro/actualización datos persona jurídica (DGII) | Форма для RNC; данные PROFALIANZA / Laguna City 23 El Batey; стр. 7–8 — responsable / solicitante |
| **9–11** | **Acta de Inscripción de Personas Jurídicas en el RNC** (DGII) | Razón: PROFALIANZA CARIBE SRL; RNC **1-33-66492-5** (133664925); alta ~16/03/2026; estado ACTIVO |

---

## Для Liya (учреждение другой SRL) — что уже есть в этих сканах

| Требование Liya | Есть? | Где |
|---|---|---|
| Current Commercial Registry Certificate | **Да** | PDF2 стр. **1–4** (vigente до 17/02/2028) |
| RNC Certificate (DGII) | **Да (Acta de Inscripción)** | PDF2 стр. **9–11** |
| ID legal representative | **Нет в этих PDF** | Нужны cédula/pasaporte Evgenii (есть отдельно в визовых папках) |
| Authority to act / sign | **Частично** | Poder (PDF1 **4–6**) — на abogada для Cámara/DGII; **Acta Asamblea** (PDF1 **16–18**) назначает Gerente Evgenii — для полномочий gerencia. Отдельной corporate resolution «на подпись incorporation другой SRL» в пакете нет |

---

## Структура папки

```
scans-polina-2026-05/
  REGISTRY.md                 ← этот файл
  01_recibo-de-documentos/
    source.pdf                ← symlink на экспорт Telegram
    pages/page-01.jpg … page-23.jpg
    pages/page-01.ocr.txt … page-23.ocr.txt
  02_calle-beller/
    source.pdf
    pages/page-01.jpg … page-11.jpg
    pages/page-01.ocr.txt … page-11.ocr.txt
```
