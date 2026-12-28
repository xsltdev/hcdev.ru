---
description: Тег center выравнивает блочное или строчное содержимое по центру родительского элемента
status: deprecated
---

# &lt;center&gt;

Тег **`<center>`** — блочный элемент, который выравнивает своё содержимое по горизонтали относительно родителя. Родителем часто выступает [`<body>`](body.md), но это не обязательно.

!!! error "Не используйте этот элемент"

    Элемент устарел в HTML 4. Для выравнивания текста используйте свойство CSS [`text-align`](../css/text-align.md). Чтобы центрировать сам блок, задайте [`margin-left`](../css/margin.md) и [`margin-right`](../css/margin.md) значение `auto` или сокращение `margin: 0 auto`.

## Синтаксис

```html
<center>...</center>
```

Закрывающий тег обязателен.

## Атрибуты

Для этого элемента доступны [универсальные атрибуты](uni-attr.md).

## Спецификации

-   [HTML Living Standard](https://html.spec.whatwg.org/multipage/obsolete.html#center)
-   [HTML 4.01](https://www.w3.org/TR/html401/present/graphics.html#edef-CENTER)

## Описание и примеры

Устаревший вариант:

```html
<center>
    Этот текст будет выровнен по центру.
    <p>И этот абзац тоже.</p>
</center>
```

Современная замена:

```html
<div class="center">
    Этот текст будет выровнен по центру.
    <p>И этот абзац тоже.</p>
</div>
```

```css
.center {
    text-align: center;
}
```

Свойство `text-align: center` центрирует содержимое [`<div>`](div.md) или [`<p>`](p.md) и не меняет размеры самого блока.

## См. также

-   [`text-align`](../css/text-align.md)
-   [`margin`](../css/margin.md)

## Ссылки

-   Тег [`<center>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/center) <sup><small>MDN</small></sup>
