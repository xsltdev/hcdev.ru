---
description: Свойство corner-inline-end-shape задаёт форму обоих углов стороны inline-end внутри области border-radius.
---

# corner-inline-end-shape

Сокращённое свойство **`corner-inline-end-shape`** задаёт форму обоих углов стороны inline-end блока внутри области [`border-radius`](border-radius.md).

Полное описание поведения форм углов и дополнительные примеры см. в статье о сокращении [`corner-shape`](corner-shape.md).

Свойство `corner-inline-end-shape` является сокращением для [`corner-start-end-shape`](corner-start-end-shape.md) и [`corner-end-end-shape`](corner-end-end-shape.md).

## Синтаксис

```css
/* Одно ключевое слово для обоих углов */
corner-inline-end-shape: squircle;
corner-inline-end-shape: scoop;

/* Одно значение superellipse() для обоих углов */
corner-inline-end-shape: superellipse(1.5);
corner-inline-end-shape: superellipse(-0.8);

/* Угол block-start/inline-end, угол block-end/inline-end */
corner-inline-end-shape: squircle scoop;
corner-inline-end-shape: squircle superellipse(-0.8);

/* Общие значения */
corner-inline-end-shape: inherit;
corner-inline-end-shape: initial;
corner-inline-end-shape: revert;
corner-inline-end-shape: revert-layer;
corner-inline-end-shape: unset;
```

### Значения

Свойство принимает одно или два значения `<corner-shape-value>`:

-   одно значение задаёт форму обоих углов inline-end;
-   два значения: первое задаёт угол block-start/inline-end, второе — угол block-end/inline-end.

Подробное описание форм см. в статье [`corner-shape`](corner-shape.md).

## Спецификации

-   [CSS Borders and Box Decorations Module Level 4](https://drafts.csswg.org/css-borders/#propdef-corner-inline-end-shape)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.corner-inline-end-shape"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div></div>
    ```

=== "CSS"

    ```css
    div {
    	box-shadow: 1px 1px 3px gray;
    	border-radius: 15% 30%;
    	corner-inline-end-shape: bevel squircle;
    	height: 180px;
    	background-color: green;
    }
    ```

## Ссылки

-   Свойство [`corner-inline-end-shape`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/corner-inline-end-shape) <sup><small>MDN</small></sup>
-   [`corner-shape`](corner-shape.md)
-   [`corner-inline-start-shape`](corner-inline-start-shape.md)
-   [`corner-block-start-shape`](corner-block-start-shape.md)
-   [`corner-block-end-shape`](corner-block-end-shape.md)
-   [`border-radius`](border-radius.md)
