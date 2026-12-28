---
description: Свойство corner-block-start-shape задаёт форму обоих углов стороны block-start внутри области border-radius.
---

# corner-block-start-shape

Сокращённое свойство **`corner-block-start-shape`** задаёт форму обоих углов стороны block-start блока внутри области [`border-radius`](border-radius.md).

Полное описание поведения форм углов и дополнительные примеры см. в статье о сокращении [`corner-shape`](corner-shape.md).

Свойство `corner-block-start-shape` является сокращением для [`corner-start-start-shape`](corner-start-start-shape.md) и [`corner-start-end-shape`](corner-start-end-shape.md).

## Синтаксис

```css
/* Одно ключевое слово для обоих углов */
corner-block-start-shape: notch;
corner-block-start-shape: squircle;

/* Одно значение superellipse() для обоих углов */
corner-block-start-shape: superellipse(2.7);
corner-block-start-shape: superellipse(-2.5);

/* Угол block-start/inline-start, угол block-start/inline-end */
corner-block-start-shape: notch squircle;
corner-block-start-shape: notch superellipse(-2.5);

/* Общие значения */
corner-block-start-shape: inherit;
corner-block-start-shape: initial;
corner-block-start-shape: revert;
corner-block-start-shape: revert-layer;
corner-block-start-shape: unset;
```

### Значения

Свойство принимает одно или два значения `<corner-shape-value>`:

-   одно значение задаёт форму обоих углов block-start;
-   два значения: первое задаёт угол block-start/inline-start, второе — угол block-start/inline-end.

Подробное описание форм см. в статье [`corner-shape`](corner-shape.md).

## Спецификации

-   [CSS Borders and Box Decorations Module Level 4](https://drafts.csswg.org/css-borders/#propdef-corner-block-start-shape)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.corner-block-start-shape"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div></div>
    ```

=== "CSS"

    ```css
    div {
    	box-shadow: 1px 1px 3px gray;
    	border-radius: 40px 60px;
    	corner-block-start-shape: scoop notch;
    	height: 180px;
    	background-color: goldenrod;
    }
    ```

## Ссылки

-   Свойство [`corner-block-start-shape`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/corner-block-start-shape) <sup><small>MDN</small></sup>
-   [`corner-shape`](corner-shape.md)
-   [`corner-block-end-shape`](corner-block-end-shape.md)
-   [`corner-inline-start-shape`](corner-inline-start-shape.md)
-   [`corner-inline-end-shape`](corner-inline-end-shape.md)
-   [`border-radius`](border-radius.md)
