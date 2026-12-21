---
title: 'CSS: маркированный список с чёрными кружками (для печати в PDF)'
visibility: private
---

# CSS: маркированный список с чёрными кружками (для печати в PDF)

## Описание

Маркеры списка через `::before` (круг `border-radius: 50%`) вместо стандартных — одинаково выглядят в браузере и при печати в PDF; отступы в сантиметрах для фирменного бланка.

**Когда применять:** HTML-документы на фирменном бланке ЦВП, печать в PDF через Chrome.

**Ключевые слова:** CSS, маркированный список, list-style, ::before, фирменный бланк, печать PDF

**Источник:** `global/docs/profaliance-firmennyj-blank-spiski.md` — «Реализация (HTML/CSS)»

## Код

```css
.content ul {
  list-style: none;
  margin: 3px 0 6px 0;
  padding: 0 0 0 1.1cm;
}
.content ul > li {
  position: relative;
  margin: 2px 0;
  text-align: justify;
  padding-left: 0.15cm;
}
.content ul > li::before {
  content: "";
  position: absolute;
  left: -0.45cm;
  top: 0.35em;
  width: 0.28em;
  height: 0.28em;
  background: #111;
  border-radius: 50%;
}
```
