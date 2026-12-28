---
description: Свойство corner-right-shape задаёт форму обоих углов правой стороны блока внутри области border-radius.
---

# corner-right-shape

Сокращённое свойство **`corner-right-shape`** задаёт форму обоих углов правой стороны блока внутри области [`border-radius`](border-radius.md).

Полное описание поведения форм углов и дополнительные примеры см. в статье о сокращении [`corner-shape`](corner-shape.md).

Свойство `corner-right-shape` является сокращением для [`corner-top-right-shape`](corner-top-right-shape.md) и [`corner-bottom-right-shape`](corner-bottom-right-shape.md).

## Синтаксис

```css
/* Одно ключевое слово для обоих углов */
corner-right-shape: bevel;
corner-right-shape: notch;

/* Одно значение superellipse() для обоих углов */
corner-right-shape: superellipse(4);
corner-right-shape: superellipse(-0.9);

/* Верхний угол, нижний угол */
corner-right-shape: bevel notch;
corner-right-shape: notch superellipse(-0.9);

/* Общие значения */
corner-right-shape: inherit;
corner-right-shape: initial;
corner-right-shape: revert;
corner-right-shape: revert-layer;
corner-right-shape: unset;
```

### Значения

Свойство принимает одно или два значения `<corner-shape-value>`:

-   одно значение задаёт форму обоих правых углов;
-   два значения: первое задаёт верхний правый угол, второе — нижний правый.

Подробное описание форм см. в статье [`corner-shape`](corner-shape.md).

## Спецификации

-   [CSS Borders and Box Decorations Module Level 4](https://drafts.csswg.org/css-borders/#propdef-corner-right-shape)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.corner-right-shape"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div></div>
    ```

=== "CSS"

    ```css
    div {
    	box-shadow: 1px 1px 3px gray;
    	border-radius: 20% 30% / 50% 40%;
    	corner-right-shape: square scoop;
    	height: 180px;
    	background-color: cyan;
    }
    ```

## Ссылки

-   Свойство [`corner-right-shape`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/corner-right-shape) <sup><small>MDN</small></sup>
-   [`corner-shape`](corner-shape.md)
-   [`corner-top-shape`](corner-top-shape.md)
-   [`corner-bottom-shape`](corner-bottom-shape.md)
-   [`corner-left-shape`](corner-left-shape.md)
-   [`border-radius`](border-radius.md)
