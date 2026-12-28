---
description: Тег font задаёт размер, цвет и гарнитуру шрифта для своего содержимого
status: deprecated
---

# &lt;font&gt;

Тег **`<font>`** задаёт размер, цвет и гарнитуру шрифта для вложенного содержимого.

!!! error "Не используйте этот элемент"

    Элемент устарел. Для оформления текста используйте свойства CSS: [`font-family`](../css/font-family.md), [`font-size`](../css/font-size.md) и [`color`](../css/color.md).

## Синтаксис

```html
<font size="3" color="#000000" face="Arial"
    >текст</font
>
```

Закрывающий тег обязателен.

## Атрибуты

`color`

: Задаёт цвет текста именем цвета или значением `#RRGGBB`.

`face`

: Список гарнитур через запятую. Браузер использует первую доступную. Если ни одна не установлена, применяется шрифт по умолчанию.

`size`

: Размер шрифта числом от `1` до `7`, где `1` — самый мелкий, а `3` — значение по умолчанию. Допускаются относительные значения вроде `+2` или `-1`.

Также для этого элемента доступны [универсальные атрибуты](uni-attr.md).

## Спецификации

-   [HTML Living Standard](https://html.spec.whatwg.org/multipage/obsolete.html#font)
-   [HTML 4.01](https://www.w3.org/TR/html401/present/graphics.html#edef-FONT)

## Описание и примеры

Устаревший вариант:

```html
<p>
    <font face="Georgia" size="5" color="#c00"
        >Важное объявление</font
    >
</p>
```

Современная замена:

```html
<p class="notice">Важное объявление</p>
```

```css
.notice {
    font-family: Georgia, serif;
    font-size: 1.5rem;
    color: #c00;
}
```

## См. также

-   [`font-family`](../css/font-family.md)
-   [`font-size`](../css/font-size.md)
-   [`color`](../css/color.md)
-   [`<big>`](big.md)

## Ссылки

-   Тег [`<font>`](https://developer.mozilla.org/ru/docs/Web/HTML/Element/font) <sup><small>MDN (рус.)</small></sup>
