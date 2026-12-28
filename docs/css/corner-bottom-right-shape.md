---
description: Свойство corner-bottom-right-shape задаёт форму нижнего правого угла блока внутри области border-radius.
---

# corner-bottom-right-shape

Свойство **`corner-bottom-right-shape`** задаёт форму нижнего правого угла блока внутри области [`border-radius`](border-radius.md).

Полное описание поведения форм углов и дополнительные примеры см. в статье о сокращении [`corner-shape`](corner-shape.md).

## Синтаксис

```css
/* Ключевые слова */
corner-bottom-right-shape: notch;
corner-bottom-right-shape: scoop;

/* Значения функции superellipse() */
corner-bottom-right-shape: superellipse(1.7);
corner-bottom-right-shape: superellipse(-3);

/* Общие значения */
corner-bottom-right-shape: inherit;
corner-bottom-right-shape: initial;
corner-bottom-right-shape: revert;
corner-bottom-right-shape: revert-layer;
corner-bottom-right-shape: unset;
```

### Значения

Свойство задаётся одним значением `<corner-shape-value>`: ключевым словом или функцией `superellipse()`. Подробное описание форм см. в статье [`corner-shape`](corner-shape.md).

## Спецификации

-   [CSS Borders and Box Decorations Module Level 4](https://drafts.csswg.org/css-borders/#propdef-corner-bottom-right-shape)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.corner-bottom-right-shape"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div></div>
    ```

=== "CSS"

    ```css
    div {
    	box-shadow: 1px 1px 3px gray;
    	border-radius: 30% / 20%;
    	corner-bottom-right-shape: notch;
    	height: 180px;
    	background-color: cyan;
    }
    ```

## Ссылки

-   Свойство [`corner-bottom-right-shape`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/corner-bottom-right-shape) <sup><small>MDN</small></sup>
-   [`corner-shape`](corner-shape.md)
-   [`corner-top-left-shape`](corner-top-left-shape.md)
-   [`corner-top-right-shape`](corner-top-right-shape.md)
-   [`corner-bottom-left-shape`](corner-bottom-left-shape.md)
-   [`border-radius`](border-radius.md)
