---
description: Свойство corner-start-start-shape задаёт форму угла block-start/inline-start внутри области border-radius.
---

# corner-start-start-shape

Свойство **`corner-start-start-shape`** задаёт форму угла блока со стороны block-start и inline-start внутри области [`border-radius`](border-radius.md).

Полное описание поведения форм углов и дополнительные примеры см. в статье о сокращении [`corner-shape`](corner-shape.md).

## Синтаксис

```css
/* Ключевые слова */
corner-start-start-shape: notch;
corner-start-start-shape: squircle;

/* Значения функции superellipse() */
corner-start-start-shape: superellipse(3);
corner-start-start-shape: superellipse(-1.5);

/* Общие значения */
corner-start-start-shape: inherit;
corner-start-start-shape: initial;
corner-start-start-shape: revert;
corner-start-start-shape: revert-layer;
corner-start-start-shape: unset;
```

### Значения

Свойство задаётся одним значением `<corner-shape-value>`: ключевым словом или функцией `superellipse()`. Подробное описание форм см. в статье [`corner-shape`](corner-shape.md).

## Спецификации

-   [CSS Borders and Box Decorations Module Level 4](https://drafts.csswg.org/css-borders/#propdef-corner-start-start-shape)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.corner-start-start-shape"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div></div>
    ```

=== "CSS"

    ```css
    div {
    	box-shadow: 1px 1px 3px gray;
    	border-radius: 40% 10px 10px;
    	corner-start-start-shape: scoop;
    	height: 180px;
    	background-color: goldenrod;
    }
    ```

## Ссылки

-   Свойство [`corner-start-start-shape`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/corner-start-start-shape) <sup><small>MDN</small></sup>
-   [`corner-shape`](corner-shape.md)
-   [`corner-start-end-shape`](corner-start-end-shape.md)
-   [`corner-end-start-shape`](corner-end-start-shape.md)
-   [`corner-end-end-shape`](corner-end-end-shape.md)
-   [`border-radius`](border-radius.md)
