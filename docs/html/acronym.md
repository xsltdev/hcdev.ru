---
description: Тег acronym (от англ. acronym — акроним) обозначает последовательность символов, которая образует акроним или аббревиатуру
status: deprecated
---

# &lt;acronym&gt;

Тег **`<acronym>`** _(от англ. **acronym** — акроним)_ позволяет явно указать, что последовательность символов является акронимом или аббревиатурой.

!!! error "Не используйте этот элемент"

    Элемент устарел. Вместо него используйте [`<abbr>`](abbr.md).

## Синтаксис

```html
<acronym title="расшифровка">текст</acronym>
```

Закрывающий тег обязателен.

## Атрибуты

Для этого элемента доступны [универсальные атрибуты](uni-attr.md). Расшифровку обычно задают атрибутом `title`.

## Спецификации

-   [HTML Living Standard](https://html.spec.whatwg.org/multipage/obsolete.html#acronym)
-   [HTML 4.01](https://www.w3.org/TR/html401/struct/text.html#edef-ACRONYM)

## Описание и примеры

```html
<p>
    <acronym title="World Wide Web">WWW</acronym>
    — только часть Интернета.
</p>
```

Оформление по умолчанию зависит от браузера: одни добавляют пунктирное подчёркивание, другие ещё и капитель. Если элемент всё же встречается в старой разметке, лучше задать стили явно или заменить его на [`<abbr>`](abbr.md).

## См. также

-   [`<abbr>`](abbr.md)

## Ссылки

-   Тег [`<acronym>`](https://developer.mozilla.org/ru/docs/Web/HTML/Element/acronym) <sup><small>MDN (рус.)</small></sup>
