---
description: Свойство y задаёт координату по оси Y левого верхнего угла SVG-элементов rect, image, foreignObject и вложенного svg.
---

# y

Свойство **`y`** задаёт координату по оси Y левого верхнего угла SVG-фигуры `<rect>`, изображения `<image>`, области просмотра `<foreignObject>` и вложенной области просмотра `<svg>` относительно пользовательской системы координат ближайшего предка `<svg>`. Если свойство задано, оно перекрывает атрибут `y` элемента.

!!!note "Примечание"

	Свойство `y` применяется только к элементам `<rect>`, `<image>`, `<foreignObject>` и `<svg>`, вложенным в `<svg>`. Оно не действует на самые внешние элементы `<svg>`, на другие SVG-элементы, а также на HTML-элементы и псевдоэлементы.

## Синтаксис

```css
/* Длины и проценты */
y: 10px;
y: 10%;

/* Общие значения */
y: inherit;
y: initial;
y: revert;
y: revert-layer;
y: unset;
```

### Значения

Значения длины и процента задают положение левого верхнего угла SVG-элемента по оси Y.

`<length>`

: Абсолютная или относительная длина в любой единице, допустимой для типа данных CSS `<length>`.

`<percentage>`

: Проценты относятся к высоте SVG `viewBox`, если он объявлен, иначе — к высоте текущей области просмотра SVG.

## Спецификации

-   [Scalable Vector Graphics (SVG) 2](https://w3c.github.io/svgwg/svg2-draft/geometry.html#Y)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.y"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg>
    	<rect width="40" height="40" x="10" y="10" />
    	<rect width="40" height="40" x="10" y="10" />
    	<rect width="40" height="40" x="10" y="10" />
    	<rect width="40" height="40" x="10" y="10" />
    </svg>
    ```

=== "CSS"

    ```css
    svg {
    	border: 1px solid;
    }

    rect {
    	fill: none;
    	stroke: black;
    	opacity: 0.8;
    }

    rect:nth-of-type(2) {
    	y: -20px;
    	fill: red;
    }

    rect:nth-of-type(3) {
    	y: 4em;
    	fill: yellow;
    }

    rect:nth-of-type(4) {
    	y: 60%;
    	fill: orange;
    }
    ```

Верхние края прямоугольников находятся на `10` (из атрибута), `-20px`, `4em` и `60%`. Прямоугольник высотой `40px`, поэтому `-20px` помещает половину красного прямоугольника за пределы области просмотра. SVG высотой `150px`, поэтому верхняя сторона оранжевого прямоугольника находится в `90px` от верха области просмотра SVG. CSS-свойство `y` перекрывает атрибут `y`.

## Ссылки

-   Свойство [`y`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/y) <sup><small>MDN</small></sup>
-   [`x`](x.md)
-   [`cx`](cx.md)
-   [`cy`](cy.md)
-   [`width`](width.md)
-   [`height`](height.md)
-   [`fill`](fill.md)
-   [`stroke`](stroke.md)
-   [`paint-order`](paint-order.md)
