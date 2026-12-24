---
title: 'ShowRPA: снимок экрана и OCR с координатами'
tags:
- система
- 1с
visibility: private
---

# ShowRPA: снимок экрана и OCR с координатами

## Описание

Снимает экран через `mss` и распознаёт фразы через RapidOCR. Для русского интерфейса 1С нужна модель `eslav`. Возвращает текст и четырёхугольные рамки.

**Когда применять:** MVP ShowRPA, проверка окружения, оцифровка фраз с экрана Windows.

**Ключевые слова:** mss, RapidOCR, eslav, OCR, координаты, скриншот, 1С

**Источник:** `ShowRPA/scripts/check_env.py`, проверено 24.12.2026 на Windows Server 2019.

## Код

```python
from PIL import Image
import mss
from rapidocr import EngineType, ModelType, OCRVersion, RapidOCR

with mss.mss() as sct:
    shot  = sct.grab(sct.monitors[1])
    frame = Image.frombytes("RGB", shot.size, shot.rgb)

engine = RapidOCR(
    params={
        "Det.engine_type": EngineType.ONNXRUNTIME,
        "Rec.engine_type": EngineType.ONNXRUNTIME,
        "Rec.lang_type": "eslav",
        "Rec.model_type": ModelType.MOBILE,
        "Rec.ocr_version": OCRVersion.PPOCRV5,
    }
)
result = engine(frame)
texts  = list(result.txts or [])
boxes  = result.boxes
```

## Варианты использования

### 24.12.2026 — ShowRPA MVP: прогрев полного кадра и склейка строк

Для живого осмотра экрана движок нужно прогреть кадром того же размера: пустой маленький кадр не загружает recognition. Для рабочего стола выключен классификатор угла, `max_side_len=1600`. Кадр на диск не пишется. Соседние слова одной строки склеиваются в фразу. Процесс DPI-aware, координаты в физических пикселях кадра 3840×2352.

```python
from showrpa.dpi import enable_dpi_awareness
from showrpa.capture import grab_screen
from showrpa.ocr import OcrEngine
from showrpa.phrases import merge_line_phrases

enable_dpi_awareness()
engine = OcrEngine()
engine.warmup(grab_screen())
frame   = grab_screen()
phrases = merge_line_phrases(engine.recognize(frame))
```
