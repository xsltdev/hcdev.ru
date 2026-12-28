---
description: Свойство corner-top-left-shape задаёт форму верхнего левого угла блока внутри области border-radius.
---

# corner-top-left-shape

Свойство **`corner-top-left-shape`** задаёт форму верхнего левого угла блока внутри области [`border-radius`](border-radius.md).

Полное описание поведения форм углов и дополнительные примеры см. в статье о сокращении [`corner-shape`](corner-shape.md).

## Синтаксис

```css
/* Ключевые слова */
corner-top-left-shape: notch;
corner-top-left-shape: squircle;

/* Значения функции superellipse() */
corner-top-left-shape: superellipse(3);
corner-top-left-shape: superellipse(-1.5);

/* Общие значения */
corner-top-left-shape: inherit;
corner-top-left-shape: initial;
corner-top-left-shape: revert;
corner-top-left-shape: revert-layer;
corner-top-left-shape: unset;
```

### Значения

Свойство задаётся одним значением `<corner-shape-value>`: ключевым словом или функцией `superellipse()`. Подробное описание форм см. в статье [`corner-shape`](corner-shape.md).

## Спецификации

-   [CSS Borders and Box Decorations Module Level 4](https://drafts.csswg.org/css-borders/#propdef-corner-top-left-shape)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.corner-top-left-shape"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div></div>
    ```

=== "CSS"

    ```css
    div {
    	box-shadow: 1px 1px 3px gray;
    	border-radius: 25% 100px;
    	corner-top-left-shape: scoop;
    	height: 180px;
    	background-color: orange;
    }
    ```

## Ссылки

-   Свойство [`corner-top-left-shape`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/corner-top-left-shape) <sup><small>MDN</small></sup>
-   [`corner-shape`](corner-shape.md)
-   [`corner-top-right-shape`](corner-top-right-shape.md)
-   [`corner-bottom-left-shape`](corner-bottom-left-shape.md)
-   [`corner-bottom-right-shape`](corner-bottom-right-shape.md)
-   [`border-radius`](border-radius.md)
