---
description: Тег nobr запрещает автоматический перенос текста на новую строку
status: deprecated
---

# &lt;nobr&gt;

Тег **`<nobr>`** запрещает автоматический перенос вложенного текста. Длинная строка может выйти за край окна, и пользователю придётся прокручивать страницу по горизонтали.

!!! error "Не используйте этот элемент"

    Элемент широко поддерживается, но никогда не входил в стандарт HTML. Вместо него используйте свойство CSS [`white-space`](../css/white-space.md) со значением `nowrap`.

## Синтаксис

```html
<nobr>текст без переноса</nobr>
```

Закрывающий тег обязателен.

## Атрибуты

Для этого элемента доступны [универсальные атрибуты](uni-attr.md).

## Спецификации

-   [HTML Living Standard](https://html.spec.whatwg.org/multipage/obsolete.html#nobr)

## Описание и примеры

Устаревший вариант:

```html
<nobr>Длинная строка без переносов</nobr>
```

Современная замена:

```html
<span class="nobr">Длинная строка без переносов</span>
```

```css
.nobr {
    white-space: nowrap;
}
```

## См. также

-   [`white-space`](../css/white-space.md)
-   [`overflow`](../css/overflow.md)
-   [`<wbr>`](wbr.md)

## Ссылки

-   Тег [`<nobr>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/nobr) <sup><small>MDN</small></sup>
