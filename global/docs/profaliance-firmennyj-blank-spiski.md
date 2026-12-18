# Фирменный бланк ЦВП — маркеры пунктов (чёрные кружки)

Канон оформления официальных писем, претензий, ответов и приложений ООО «Центр Внедрения Профальянс» (HTML → PDF). Полный стандарт бланка — `.cursor/rules/corporate-document-style.mdc`.

## Правило

В маркированных списках на фирменном бланке использовать **заполненные чёрные кружки**, не звёздочки `*`, не дефисы `-`, не «пустые» `○` и не квадраты.

```
✅ • пункт (чёрный кружок)
❌ * пункт
❌ - пункт
❌ ○ пункт
```

В Markdown-исходнике по-прежнему допустим синтаксис `* пункт` / `- пункт`; при сборке HTML/PDF маркеры должны стать чёрными кружками.

## Почему

При конвертации MD→HTML с расширением `nl2br` строки вида `* текст` часто остаются **буквальными звёздочками** в абзаце (`<p>* текст<br />…</p>`), а не превращаются в `<ul><li>`. В PDF это выглядит как сырой markdown и не соответствует деловому бланку. Замечено при сборке исх. № 20260915-02 (ответ ИП Нагих).

## Реализация (HTML/CSS)

1. Собирать списки как настоящие `<ul><li>` (без `nl2br` на списках; перед блоком `* ` — пустая строка в MD).
2. Стилизовать кружки через `::before` (надёжнее, чем `list-style-type: disc` в Chrome headless):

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

3. Нумерованные списки (`<ol>`) оставлять арабскими цифрами — кружки только для маркированных.

## Связанные правила

- `.cursor/rules/corporate-document-style.mdc` — бланк, шапка, колонтитулы, Chrome `--print-to-pdf`
- `knowledgebase/docs/publikaciya-summ-s-ukazatelem-valyuty.md` — неразрывные пробелы в суммах
- `knowledgebase/docs/profaliance-naimenovanie-po-ustavu.md` — уставное наименование
