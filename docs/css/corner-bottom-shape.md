---
description: Свойство corner-bottom-shape задаёт форму обоих углов нижней стороны блока внутри области border-radius.
---

# corner-bottom-shape

Сокращённое свойство **`corner-bottom-shape`** задаёт форму обоих углов нижней стороны блока внутри области [`border-radius`](border-radius.md).

Полное описание поведения форм углов и дополнительные примеры см. в статье о сокращении [`corner-shape`](corner-shape.md).

Свойство `corner-bottom-shape` является сокращением для [`corner-bottom-left-shape`](corner-bottom-left-shape.md) и [`corner-bottom-right-shape`](corner-bottom-right-shape.md).

## Синтаксис

```css
/* Одно ключевое слово для обоих углов */
corner-bottom-shape: scoop;
corner-bottom-shape: square;

/* Одно значение superellipse() для обоих углов */
corner-bottom-shape: superellipse(0.7);
corner-bottom-shape: superellipse(-2.8);

/* Левый угол, правый угол */
corner-bottom-shape: scoop square;
corner-bottom-shape: scoop superellipse(0.7);

/* Общие значения */
corner-bottom-shape: inherit;
corner-bottom-shape: initial;
corner-bottom-shape: revert;
corner-bottom-shape: revert-layer;
corner-bottom-shape: unset;
```

### Значения

Свойство принимает одно или два значения `<corner-shape-value>`:

-   одно значение задаёт форму обоих нижних углов;
-   два значения: первое задаёт нижний левый угол, второе — нижний правый.

Подробное описание форм см. в статье [`corner-shape`](corner-shape.md).

## Спецификации

-   [CSS Borders and Box Decorations Module Level 4](https://drafts.csswg.org/css-borders/#propdef-corner-bottom-shape)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.corner-bottom-shape"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div></div>
    ```

=== "CSS"

    ```css
    div {
    	box-shadow: 1px 1px 3px gray;
    	border-radius: 60px 30px 20% 40%;
    	corner-bottom-shape: square squircle;
    	height: 180px;
    	background-color: orange;
    }
    ```

## Ссылки

-   Свойство [`corner-bottom-shape`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/corner-bottom-shape) <sup><small>MDN</small></sup>
-   [`corner-shape`](corner-shape.md)
-   [`corner-top-shape`](corner-top-shape.md)
-   [`corner-left-shape`](corner-left-shape.md)
-   [`corner-right-shape`](corner-right-shape.md)
-   [`border-radius`](border-radius.md)
