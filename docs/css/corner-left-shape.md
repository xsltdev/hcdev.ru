---
description: Свойство corner-left-shape задаёт форму обоих углов левой стороны блока внутри области border-radius.
---

# corner-left-shape

Сокращённое свойство **`corner-left-shape`** задаёт форму обоих углов левой стороны блока внутри области [`border-radius`](border-radius.md).

Полное описание поведения форм углов и дополнительные примеры см. в статье о сокращении [`corner-shape`](corner-shape.md).

Свойство `corner-left-shape` является сокращением для [`corner-top-left-shape`](corner-top-left-shape.md) и [`corner-bottom-left-shape`](corner-bottom-left-shape.md).

## Синтаксис

```css
/* Одно ключевое слово для обоих углов */
corner-left-shape: round;
corner-left-shape: bevel;

/* Одно значение superellipse() для обоих углов */
corner-left-shape: superellipse(1.2);
corner-left-shape: superellipse(-2.5);

/* Верхний угол, нижний угол */
corner-left-shape: round bevel;
corner-left-shape: bevel superellipse(1.2);

/* Общие значения */
corner-left-shape: inherit;
corner-left-shape: initial;
corner-left-shape: revert;
corner-left-shape: revert-layer;
corner-left-shape: unset;
```

### Значения

Свойство принимает одно или два значения `<corner-shape-value>`:

-   одно значение задаёт форму обоих левых углов;
-   два значения: первое задаёт верхний левый угол, второе — нижний левый.

Подробное описание форм см. в статье [`corner-shape`](corner-shape.md).

## Спецификации

-   [CSS Borders and Box Decorations Module Level 4](https://drafts.csswg.org/css-borders/#propdef-corner-left-shape)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.corner-left-shape"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div></div>
    ```

=== "CSS"

    ```css
    div {
    	box-shadow: 1px 1px 3px gray;
    	border-radius: 20px 40px / 60px 80px;
    	corner-left-shape: notch bevel;
    	height: 180px;
    	background-color: green;
    }
    ```

## Ссылки

-   Свойство [`corner-left-shape`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/corner-left-shape) <sup><small>MDN</small></sup>
-   [`corner-shape`](corner-shape.md)
-   [`corner-top-shape`](corner-top-shape.md)
-   [`corner-bottom-shape`](corner-bottom-shape.md)
-   [`corner-right-shape`](corner-right-shape.md)
-   [`border-radius`](border-radius.md)
