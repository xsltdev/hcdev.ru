---
description: Свойство corner-inline-start-shape задаёт форму обоих углов стороны inline-start внутри области border-radius.
---

# corner-inline-start-shape

Сокращённое свойство **`corner-inline-start-shape`** задаёт форму обоих углов стороны inline-start блока внутри области [`border-radius`](border-radius.md).

Полное описание поведения форм углов и дополнительные примеры см. в статье о сокращении [`corner-shape`](corner-shape.md).

Свойство `corner-inline-start-shape` является сокращением для [`corner-start-start-shape`](corner-start-start-shape.md) и [`corner-end-start-shape`](corner-end-start-shape.md).

## Синтаксис

```css
/* Одно ключевое слово для обоих углов */
corner-inline-start-shape: round;
corner-inline-start-shape: bevel;

/* Одно значение superellipse() для обоих углов */
corner-inline-start-shape: superellipse(0.5);
corner-inline-start-shape: superellipse(-3);

/* Угол block-start/inline-start, угол block-end/inline-start */
corner-inline-start-shape: round bevel;
corner-inline-start-shape: round superellipse(0.5);

/* Общие значения */
corner-inline-start-shape: inherit;
corner-inline-start-shape: initial;
corner-inline-start-shape: revert;
corner-inline-start-shape: revert-layer;
corner-inline-start-shape: unset;
```

### Значения

Свойство принимает одно или два значения `<corner-shape-value>`:

-   одно значение задаёт форму обоих углов inline-start;
-   два значения: первое задаёт угол block-start/inline-start, второе — угол block-end/inline-start.

Подробное описание форм см. в статье [`corner-shape`](corner-shape.md).

## Спецификации

-   [CSS Borders and Box Decorations Module Level 4](https://drafts.csswg.org/css-borders/#propdef-corner-inline-start-shape)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.corner-inline-start-shape"></bndby-browser-compat>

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
    	corner-inline-start-shape: square bevel;
    	height: 180px;
    	background-color: orange;
    }
    ```

## Ссылки

-   Свойство [`corner-inline-start-shape`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/corner-inline-start-shape) <sup><small>MDN</small></sup>
-   [`corner-shape`](corner-shape.md)
-   [`corner-inline-end-shape`](corner-inline-end-shape.md)
-   [`corner-block-start-shape`](corner-block-start-shape.md)
-   [`corner-block-end-shape`](corner-block-end-shape.md)
-   [`border-radius`](border-radius.md)
