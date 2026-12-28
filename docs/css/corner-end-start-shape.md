---
description: Свойство corner-end-start-shape задаёт форму угла block-end/inline-start внутри области border-radius.
---

# corner-end-start-shape

Свойство **`corner-end-start-shape`** задаёт форму угла блока со стороны block-end и inline-start внутри области [`border-radius`](border-radius.md).

Полное описание поведения форм углов и дополнительные примеры см. в статье о сокращении [`corner-shape`](corner-shape.md).

## Синтаксис

```css
/* Ключевые слова */
corner-end-start-shape: round;
corner-end-start-shape: scoop;

/* Значения функции superellipse() */
corner-end-start-shape: superellipse(0.2);
corner-end-start-shape: superellipse(-5);

/* Общие значения */
corner-end-start-shape: inherit;
corner-end-start-shape: initial;
corner-end-start-shape: revert;
corner-end-start-shape: revert-layer;
corner-end-start-shape: unset;
```

### Значения

Свойство задаётся одним значением `<corner-shape-value>`: ключевым словом или функцией `superellipse()`. Подробное описание форм см. в статье [`corner-shape`](corner-shape.md).

## Спецификации

-   [CSS Borders and Box Decorations Module Level 4](https://drafts.csswg.org/css-borders/#propdef-corner-end-start-shape)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.corner-end-start-shape"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div></div>
    ```

=== "CSS"

    ```css
    div {
    	box-shadow: 1px 1px 3px gray;
    	border-radius: 60px / 20%;
    	corner-end-start-shape: bevel;
    	height: 180px;
    	background-color: orange;
    }
    ```

## Ссылки

-   Свойство [`corner-end-start-shape`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/corner-end-start-shape) <sup><small>MDN</small></sup>
-   [`corner-shape`](corner-shape.md)
-   [`corner-start-start-shape`](corner-start-start-shape.md)
-   [`corner-start-end-shape`](corner-start-end-shape.md)
-   [`corner-end-end-shape`](corner-end-end-shape.md)
-   [`border-radius`](border-radius.md)
