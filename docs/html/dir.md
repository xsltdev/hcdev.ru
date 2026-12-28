---
description: Тег dir (от англ. directory — каталог) использовался как контейнер списка файлов и папок
status: deprecated
---

# &lt;dir&gt;

Тег **`<dir>`** _(от англ. **dir**ectory — каталог)_ служил контейнером для списка файлов и папок. Браузер мог оформлять такой список своими стилями и значками.

!!! error "Не используйте этот элемент"

    Элемент устарел в HTML 4 и затем полностью удалён из языка. Для любых списков, включая списки файлов, используйте [`<ul>`](ul.md).

## Синтаксис

```html
<dir>
    <li>файл</li>
</dir>
```

## Атрибуты

`compact`

: Устаревший логический атрибут. Предлагал отображать список компактно. Работал не во всех браузерах.

Также для этого элемента доступны [универсальные атрибуты](uni-attr.md).

## Спецификации

-   [HTML Living Standard](https://html.spec.whatwg.org/multipage/obsolete.html#dir)
-   [HTML 4.01](https://www.w3.org/TR/html401/struct/lists.html#edef-DIR)

## Описание и примеры

```html
<dir>
    <li>index.html</li>
    <li>styles.css</li>
    <li>images/</li>
</dir>
```

Современная замена:

```html
<ul>
    <li>index.html</li>
    <li>styles.css</li>
    <li>images/</li>
</ul>
```

## См. также

-   [`<ul>`](ul.md)
-   [`<ol>`](ol.md)
-   [`<li>`](li.md)
-   [`<menu>`](menu.md)

## Ссылки

-   Тег [`<dir>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dir) <sup><small>MDN</small></sup>
