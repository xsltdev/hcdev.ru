---
description: Свойство stroke задаёт цвет или SVG-источник заливки, которым рисуется обводка элемента.
---

# stroke

Свойство **`stroke`** задаёт цвет или SVG-источник заливки (_paint server_), которым рисуется обводка элемента. Поэтому `stroke` действует только на элементы, у которых может быть обводка, например `<rect>` или `<ellipse>`. Если свойство объявлено, его значение перекрывает атрибут `stroke` элемента. Поскольку свойство наследуется, его можно задать на группе `<g>`.

!!!note "Примечание"

	По черновику CSS Fill and Stroke Module Level 3 от 4 апреля 2017 года свойство `stroke` является сокращением для ряда других свойств обводки. На практике браузеры не позволяют задавать через `stroke` толщину или штриховку и обрабатывают его как прямой аналог SVG-атрибута `stroke`.

## Синтаксис

```css
/* Разные цветовые значения */
stroke: rgb(153 51 102 / 1);
stroke: color-mix(in lch, var(--primaryColor) 35%, gray 15%);
stroke: dodgerblue;
stroke: currentColor;
stroke: transparent;
stroke: context-stroke;

/* Общие значения */
stroke: inherit;
stroke: initial;
stroke: revert;
stroke: revert-layer;
stroke: unset;
```

### Значения

`<color>`

: Задаёт отрисовку обводки любым корректным CSS-цветом.

`<image>`

: Задаёт отрисовку обводки тем, что в SVG называют источником заливки: SVG-градиентом или узором. CSS-градиенты со свойством `stroke` использовать нельзя.

`context-stroke`

: Элемент «наследует» описание обводки от своего контекстного элемента. Если корректного контекстного элемента нет, обводка не рисуется.

## Спецификации

-   [Scalable Vector Graphics (SVG) 2](https://w3c.github.io/svgwg/svg2-draft/painting.html#StrokeProperty)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.stroke"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg>
    	<g fill="none" stroke="gray" stroke-width="10">
    		<circle cx="100" cy="100" r="40" />
    		<rect x="20" y="20" width="80" height="80" />
    	</g>
    </svg>
    ```

=== "CSS"

    ```css
    rect {
    	stroke: rebeccapurple;
    }

    circle {
    	stroke: red;
    }
    ```

Группа `<g>` задаёт серую обводку по умолчанию. CSS перекрывает её: прямоугольник получает цвет `rebeccapurple`, окружность — красный.

## Ссылки

-   Свойство [`stroke`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/stroke) <sup><small>MDN</small></sup>
-   [`stroke-dasharray`](stroke-dasharray.md)
-   [`stroke-dashoffset`](stroke-dashoffset.md)
-   [`stroke-linecap`](stroke-linecap.md)
-   [`stroke-linejoin`](stroke-linejoin.md)
-   [`stroke-miterlimit`](stroke-miterlimit.md)
-   [`stroke-opacity`](stroke-opacity.md)
-   [`stroke-width`](stroke-width.md)
-   [`paint-order`](paint-order.md)
