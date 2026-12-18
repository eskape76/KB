# Фирменный бланк Juntonia

По [Master Brand Guidelines V2.0](../../JUNTONIA_Master_Brand_Guidelines_V2_EN.docx) (Concept C).

| Файл | Назначение |
|---|---|
| `juntonia-letterhead.css` | Стили бланка + `@page` для PDF |
| `juntonia-letterhead-blank.html` | Пустой шаблон |
| `assets/juntonia-symbol.png` | Символ на Forest (app icon) |

**Шрифты:** Satoshi 600–700 (заголовки / бренд), Inter 400–600 (тело). Подключаются с Fontshare / Google Fonts.

**Цвета:** Forest `#0B3E37`, Ivory `#F7F5EE`, Charcoal `#33383C`, Sage `#92C88A`, Sand `#E3B983`.

Пример заполненного бланка: [`../odoo-app-icons/ICON-FORMAT-letterhead.html`](../odoo-app-icons/ICON-FORMAT-letterhead.html).

PDF:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless=new --disable-gpu --no-sandbox --no-pdf-header-footer \
  --print-to-pdf="ICON-FORMAT-letterhead.pdf" \
  "file://$(pwd)/../odoo-app-icons/ICON-FORMAT-letterhead.html"
```
