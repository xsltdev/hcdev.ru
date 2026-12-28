---
description: Свойство x задаёт координату по оси X левого верхнего угла SVG-элементов rect, image, foreignObject и вложенного svg.
---

# x

Свойство **`x`** задаёт координату по оси X левого верхнего угла SVG-фигуры `<rect>`, изображения `<image>`, области просмотра `<foreignObject>` или вложенной области просмотра `<svg>` относительно пользовательской системы координат ближайшего предка `<svg>`. Если свойство задано, оно перекрывает атрибут `x` элемента.

!!!note "Примечание"

	Свойство `x` применяется только к элементам `<rect>`, `<image>`, `<foreignObject>` и `<svg>`, вложенным в `<svg>`. Оно не действует на самые внешние элементы `<svg>`, на другие SVG-элементы, а также на HTML-элементы и псевдоэлементы.

## Синтаксис

```css
/* Длины и проценты */
x: 40px;
x: 40%;

/* Общие значения */
x: inherit;
x: initial;
x: revert;
x: revert-layer;
x: unset;
```

### Значения

Значения длины и процента задают положение левого верхнего угла контейнера SVG-элемента по оси X.

`<length>`

: Абсолютная или относительная длина в любой единице, допустимой для типа данных CSS `<length>`.

`<percentage>`

: Проценты относятся к ширине SVG `viewBox`, если он объявлен, иначе — к ширине текущей области просмотра SVG.

## Спецификации

-   [Scalable Vector Graphics (SVG) 2](https://w3c.github.io/svgwg/svg2-draft/geometry.html#X)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.x"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg xmlns="http://www.w3.org/2000/svg">
    	<rect width="100" height="100" x="10" y="10" />
    	<rect width="100" height="100" x="10" y="10" />
    	<rect width="100" height="100" x="10" y="10" />
    	<rect width="100" height="100" x="10" y="10" />
    </svg>
    ```

=== "CSS"

    ```css
    svg {
    	border: 1px solid;
    	width: 300px;
    }

    rect {
    	fill: none;
    	stroke: black;
    	opacity: 0.8;
    }

    rect:nth-of-type(2) {
    	x: 3em;
    	fill: red;
    }

    rect:nth-of-type(3) {
    	x: 180px;
    	fill: yellow;
    }

    rect:nth-of-type(4) {
    	x: 50%;
    	fill: orange;
    }
    ```

Левые края прямоугольников находятся на `10` (из атрибута), `3em`, `180px` и `50%`. SVG шириной `300px`, поэтому левая сторона последнего прямоугольника находится на отметке `150px`. CSS-свойство `x` перекрывает атрибут `x`.

## Ссылки

-   Свойство [`x`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/x) <sup><small>MDN</small></sup>
-   [`y`](y.md)
-   [`cx`](cx.md)
-   [`cy`](cy.md)
-   [`width`](width.md)
-   [`height`](height.md)
-   [`fill`](fill.md)
-   [`stroke`](stroke.md)
-   [`paint-order`](paint-order.md)
