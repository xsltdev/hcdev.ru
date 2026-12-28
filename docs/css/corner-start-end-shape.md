---
description: Свойство corner-start-end-shape задаёт форму угла block-start/inline-end внутри области border-radius.
---

# corner-start-end-shape

Свойство **`corner-start-end-shape`** задаёт форму угла блока со стороны block-start и inline-end внутри области [`border-radius`](border-radius.md).

Полное описание поведения форм углов и дополнительные примеры см. в статье о сокращении [`corner-shape`](corner-shape.md).

## Синтаксис

```css
/* Ключевые слова */
corner-start-end-shape: square;
corner-start-end-shape: bevel;

/* Значения функции superellipse() */
corner-start-end-shape: superellipse(1.5);
corner-start-end-shape: superellipse(-2.2);

/* Общие значения */
corner-start-end-shape: inherit;
corner-start-end-shape: initial;
corner-start-end-shape: revert;
corner-start-end-shape: revert-layer;
corner-start-end-shape: unset;
```

### Значения

Свойство задаётся одним значением `<corner-shape-value>`: ключевым словом или функцией `superellipse()`. Подробное описание форм см. в статье [`corner-shape`](corner-shape.md).

## Спецификации

-   [CSS Borders and Box Decorations Module Level 4](https://drafts.csswg.org/css-borders/#propdef-corner-start-end-shape)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.corner-start-end-shape"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div></div>
    ```

=== "CSS"

    ```css
    div {
    	box-shadow: 1px 1px 3px gray;
    	border-radius: 20px 40px 60px 80px;
    	corner-start-end-shape: notch;
    	height: 180px;
    	background-color: cyan;
    }
    ```

## Ссылки

-   Свойство [`corner-start-end-shape`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/corner-start-end-shape) <sup><small>MDN</small></sup>
-   [`corner-shape`](corner-shape.md)
-   [`corner-start-start-shape`](corner-start-start-shape.md)
-   [`corner-end-start-shape`](corner-end-start-shape.md)
-   [`corner-end-end-shape`](corner-end-end-shape.md)
-   [`border-radius`](border-radius.md)
