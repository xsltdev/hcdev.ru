---
description: Свойство corner-bottom-left-shape задаёт форму нижнего левого угла блока внутри области border-radius.
---

# corner-bottom-left-shape

Свойство **`corner-bottom-left-shape`** задаёт форму нижнего левого угла блока внутри области [`border-radius`](border-radius.md).

Полное описание поведения форм углов и дополнительные примеры см. в статье о сокращении [`corner-shape`](corner-shape.md).

## Синтаксис

```css
/* Ключевые слова */
corner-bottom-left-shape: bevel;
corner-bottom-left-shape: round;

/* Значения функции superellipse() */
corner-bottom-left-shape: superellipse(0.7);
corner-bottom-left-shape: superellipse(-1.9);

/* Общие значения */
corner-bottom-left-shape: inherit;
corner-bottom-left-shape: initial;
corner-bottom-left-shape: revert;
corner-bottom-left-shape: revert-layer;
corner-bottom-left-shape: unset;
```

### Значения

Свойство задаётся одним значением `<corner-shape-value>`: ключевым словом или функцией `superellipse()`. Подробное описание форм см. в статье [`corner-shape`](corner-shape.md).

## Спецификации

-   [CSS Borders and Box Decorations Module Level 4](https://drafts.csswg.org/css-borders/#propdef-corner-bottom-left-shape)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.corner-bottom-left-shape"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div></div>
    ```

=== "CSS"

    ```css
    div {
    	box-shadow: 1px 1px 3px gray;
    	border-radius: 80px 40% 60px 20%;
    	corner-bottom-left-shape: squircle;
    	height: 180px;
    	background-color: goldenrod;
    }
    ```

## Ссылки

-   Свойство [`corner-bottom-left-shape`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/corner-bottom-left-shape) <sup><small>MDN</small></sup>
-   [`corner-shape`](corner-shape.md)
-   [`corner-top-left-shape`](corner-top-left-shape.md)
-   [`corner-top-right-shape`](corner-top-right-shape.md)
-   [`corner-bottom-right-shape`](corner-bottom-right-shape.md)
-   [`border-radius`](border-radius.md)
