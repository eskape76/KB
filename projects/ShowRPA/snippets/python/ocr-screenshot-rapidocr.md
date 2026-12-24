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
