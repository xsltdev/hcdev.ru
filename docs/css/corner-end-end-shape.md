---
description: Свойство corner-end-end-shape задаёт форму угла block-end/inline-end внутри области border-radius.
---

# corner-end-end-shape

Свойство **`corner-end-end-shape`** задаёт форму угла блока со стороны block-end и inline-end внутри области [`border-radius`](border-radius.md).

Полное описание поведения форм углов и дополнительные примеры см. в статье о сокращении [`corner-shape`](corner-shape.md).

## Синтаксис

```css
/* Ключевые слова */
corner-end-end-shape: scoop;
corner-end-end-shape: notch;

/* Значения функции superellipse() */
corner-end-end-shape: superellipse(4);
corner-end-end-shape: superellipse(-0.5);

/* Общие значения */
corner-end-end-shape: inherit;
corner-end-end-shape: initial;
corner-end-end-shape: revert;
corner-end-end-shape: revert-layer;
corner-end-end-shape: unset;
```

### Значения

Свойство задаётся одним значением `<corner-shape-value>`: ключевым словом или функцией `superellipse()`. Подробное описание форм см. в статье [`corner-shape`](corner-shape.md).

## Спецификации

-   [CSS Borders and Box Decorations Module Level 4](https://drafts.csswg.org/css-borders/#propdef-corner-end-end-shape)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.corner-end-end-shape"></bndby-browser-compat>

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
    	corner-end-end-shape: squircle;
    	height: 180px;
    	background-color: green;
    }
    ```

## Ссылки

-   Свойство [`corner-end-end-shape`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/corner-end-end-shape) <sup><small>MDN</small></sup>
-   [`corner-shape`](corner-shape.md)
-   [`corner-start-start-shape`](corner-start-start-shape.md)
-   [`corner-start-end-shape`](corner-start-end-shape.md)
-   [`corner-end-start-shape`](corner-end-start-shape.md)
-   [`border-radius`](border-radius.md)
