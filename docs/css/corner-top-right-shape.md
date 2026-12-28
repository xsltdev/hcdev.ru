---
description: Свойство corner-top-right-shape задаёт форму верхнего правого угла блока внутри области border-radius.
---

# corner-top-right-shape

Свойство **`corner-top-right-shape`** задаёт форму верхнего правого угла блока внутри области [`border-radius`](border-radius.md).

Полное описание поведения форм углов и дополнительные примеры см. в статье о сокращении [`corner-shape`](corner-shape.md).

## Синтаксис

```css
/* Ключевые слова */
corner-top-right-shape: scoop;
corner-top-right-shape: square;

/* Значения функции superellipse() */
corner-top-right-shape: superellipse(2.2);
corner-top-right-shape: superellipse(-2.5);

/* Общие значения */
corner-top-right-shape: inherit;
corner-top-right-shape: initial;
corner-top-right-shape: revert;
corner-top-right-shape: revert-layer;
corner-top-right-shape: unset;
```

### Значения

Свойство задаётся одним значением `<corner-shape-value>`: ключевым словом или функцией `superellipse()`. Подробное описание форм см. в статье [`corner-shape`](corner-shape.md).

## Спецификации

-   [CSS Borders and Box Decorations Module Level 4](https://drafts.csswg.org/css-borders/#propdef-corner-top-right-shape)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.corner-top-right-shape"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div></div>
    ```

=== "CSS"

    ```css
    div {
    	box-shadow: 1px 1px 3px gray;
    	border-radius: 60px;
    	corner-top-right-shape: bevel;
    	height: 180px;
    	background-color: green;
    }
    ```

## Ссылки

-   Свойство [`corner-top-right-shape`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/corner-top-right-shape) <sup><small>MDN</small></sup>
-   [`corner-shape`](corner-shape.md)
-   [`corner-top-left-shape`](corner-top-left-shape.md)
-   [`corner-bottom-left-shape`](corner-bottom-left-shape.md)
-   [`corner-bottom-right-shape`](corner-bottom-right-shape.md)
-   [`border-radius`](border-radius.md)
