---
description: Свойство corner-block-end-shape задаёт форму обоих углов стороны block-end внутри области border-radius.
---

# corner-block-end-shape

Сокращённое свойство **`corner-block-end-shape`** задаёт форму обоих углов стороны block-end блока внутри области [`border-radius`](border-radius.md).

Полное описание поведения форм углов и дополнительные примеры см. в статье о сокращении [`corner-shape`](corner-shape.md).

Свойство `corner-block-end-shape` является сокращением для [`corner-end-start-shape`](corner-end-start-shape.md) и [`corner-end-end-shape`](corner-end-end-shape.md).

## Синтаксис

```css
/* Одно ключевое слово для обоих углов */
corner-block-end-shape: square;
corner-block-end-shape: scoop;

/* Одно значение superellipse() для обоих углов */
corner-block-end-shape: superellipse(3.5);
corner-block-end-shape: superellipse(-1.9);

/* Угол block-end/inline-start, угол block-end/inline-end */
corner-block-end-shape: square scoop;
corner-block-end-shape: square superellipse(-1.9);

/* Общие значения */
corner-block-end-shape: inherit;
corner-block-end-shape: initial;
corner-block-end-shape: revert;
corner-block-end-shape: revert-layer;
corner-block-end-shape: unset;
```

### Значения

Свойство принимает одно или два значения `<corner-shape-value>`:

-   одно значение задаёт форму обоих углов block-end;
-   два значения: первое задаёт угол block-end/inline-start, второе — угол block-end/inline-end.

Подробное описание форм см. в статье [`corner-shape`](corner-shape.md).

## Спецификации

-   [CSS Borders and Box Decorations Module Level 4](https://drafts.csswg.org/css-borders/#propdef-corner-block-end-shape)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.corner-block-end-shape"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div></div>
    ```

=== "CSS"

    ```css
    div {
    	box-shadow: 1px 1px 3px gray;
    	border-radius: 80px / 40px;
    	corner-block-end-shape: notch square;
    	height: 180px;
    	background-color: cyan;
    }
    ```

## Ссылки

-   Свойство [`corner-block-end-shape`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/corner-block-end-shape) <sup><small>MDN</small></sup>
-   [`corner-shape`](corner-shape.md)
-   [`corner-block-start-shape`](corner-block-start-shape.md)
-   [`corner-inline-start-shape`](corner-inline-start-shape.md)
-   [`corner-inline-end-shape`](corner-inline-end-shape.md)
-   [`border-radius`](border-radius.md)
