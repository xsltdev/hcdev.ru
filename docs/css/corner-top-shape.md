---
description: Свойство corner-top-shape задаёт форму обоих углов верхней стороны блока внутри области border-radius.
---

# corner-top-shape

Сокращённое свойство **`corner-top-shape`** задаёт форму обоих углов верхней стороны блока внутри области [`border-radius`](border-radius.md).

Полное описание поведения форм углов и дополнительные примеры см. в статье о сокращении [`corner-shape`](corner-shape.md).

Свойство `corner-top-shape` является сокращением для [`corner-top-left-shape`](corner-top-left-shape.md) и [`corner-top-right-shape`](corner-top-right-shape.md).

## Синтаксис

```css
/* Одно ключевое слово для обоих углов */
corner-top-shape: notch;
corner-top-shape: squircle;

/* Одно значение superellipse() для обоих углов */
corner-top-shape: superellipse(3);
corner-top-shape: superellipse(-1.5);

/* Левый угол, правый угол */
corner-top-shape: notch squircle;
corner-top-shape: notch superellipse(-1.5);

/* Общие значения */
corner-top-shape: inherit;
corner-top-shape: initial;
corner-top-shape: revert;
corner-top-shape: revert-layer;
corner-top-shape: unset;
```

### Значения

Свойство принимает одно или два значения `<corner-shape-value>`:

-   одно значение задаёт форму обоих верхних углов;
-   два значения: первое задаёт верхний левый угол, второе — верхний правый.

Подробное описание форм см. в статье [`corner-shape`](corner-shape.md).

## Спецификации

-   [CSS Borders and Box Decorations Module Level 4](https://drafts.csswg.org/css-borders/#propdef-corner-top-shape)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.corner-top-shape"></bndby-browser-compat>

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
    	corner-top-shape: scoop notch;
    	height: 180px;
    	background-color: goldenrod;
    }
    ```

## Ссылки

-   Свойство [`corner-top-shape`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/corner-top-shape) <sup><small>MDN</small></sup>
-   [`corner-shape`](corner-shape.md)
-   [`corner-bottom-shape`](corner-bottom-shape.md)
-   [`corner-left-shape`](corner-left-shape.md)
-   [`corner-right-shape`](corner-right-shape.md)
-   [`border-radius`](border-radius.md)
