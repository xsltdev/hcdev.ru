---
description: Свойство stroke-opacity задаёт непрозрачность обводки SVG-фигуры, не затрагивая заливку элемента.
---

# stroke-opacity

Свойство **`stroke-opacity`** задаёт непрозрачность обводки SVG-фигуры. Эффект совпадает с [`opacity`](opacity.md), но применяется только к обводке, а не ко всему элементу. Если свойство задано, оно перекрывает атрибут `stroke-opacity` элемента.

Свойство применяется к SVG-фигурам и текстовым элементам. Поскольку оно наследуется, его можно задать, например, на `<g>`.

Обводка фигуры частично перекрывает её заливку, поэтому при непрозрачности меньше `1` в зоне перекрытия заливка смешивается с обводкой. Чтобы этого избежать, можно задать общую непрозрачность свойством `opacity` или поместить обводку позади заливки атрибутом [`paint-order`](paint-order.md).

## Синтаксис

```css
/* Числовые и процентные значения */
stroke-opacity: 1;
stroke-opacity: 0.3;
stroke-opacity: 50%;

/* Общие значения */
stroke-opacity: inherit;
stroke-opacity: initial;
stroke-opacity: revert;
stroke-opacity: revert-layer;
stroke-opacity: unset;
```

### Значения

`<number>`

: Любое действительное число от 0 до 1 включительно. Значение `0` делает обводку полностью прозрачной, `1` — полностью непрозрачной. Значения вне диапазона обрезаются до ближайшей границы, поэтому отрицательные значения становятся `0`.

`<percentage>`

: То же, что `<number>`, но допустимый диапазон — от 0% до 100%, и обрезка выполняется относительно этого диапазона.

## Спецификации

-   [CSS Fill and Stroke Module Level 3](https://drafts.csswg.org/fill-stroke-3/#stroke-opacity)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.stroke-opacity"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg viewBox="0 0 39 36" xmlns="http://www.w3.org/2000/svg">
    	<g stroke="black" stroke-width="1" fill="dodgerblue">
    		<path d="M1,5 l7,-3 l7,3 m2,0 l3.5,-3 l3.5,3 m2,0 l2,-3 l2,3 m2,0 l0.75,-3 l0.75,3 m2,0 l0.5,-3 l0.5,3" />
    		<path d="M1,12 l7,-3 l7,3 m2,0 l3.5,-3 l3.5,3 m2,0 l2,-3 l2,3 m2,0 l0.75,-3 l0.75,3 m2,0 l0.5,-3 l0.5,3" />
    		<path d="M1,19 l7,-3 l7,3 m2,0 l3.5,-3 l3.5,3 m2,0 l2,-3 l2,3 m2,0 l0.75,-3 l0.75,3 m2,0 l0.5,-3 l0.5,3" />
    		<path d="M1,26 l7,-3 l7,3 m2,0 l3.5,-3 l3.5,3 m2,0 l2,-3 l2,3 m2,0 l0.75,-3 l0.75,3 m2,0 l0.5,-3 l0.5,3" />
    		<path d="M1,33 l7,-3 l7,3 m2,0 l3.5,-3 l3.5,3 m2,0 l2,-3 l2,3 m2,0 l0.75,-3 l0.75,3 m2,0 l0.5,-3 l0.5,3" />
    	</g>
    </svg>
    ```

=== "CSS"

    ```css
    g path:nth-child(1) {
    	stroke-opacity: 0.2;
    }
    g path:nth-child(2) {
    	stroke-opacity: 0.4;
    }
    g path:nth-child(3) {
    	stroke-opacity: 0.6;
    }
    g path:nth-child(4) {
    	stroke-opacity: 0.8;
    }
    g path:nth-child(5) {
    	stroke-opacity: 1;
    }
    ```

На первых четырёх путях заливка просвечивает сквозь внутреннюю половину обводки. На пятом пути обводка полностью непрозрачна.

## Ссылки

-   Свойство [`stroke-opacity`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/stroke-opacity) <sup><small>MDN</small></sup>
-   [`opacity`](opacity.md)
-   [`paint-order`](paint-order.md)
-   [`stroke`](stroke.md)
-   [`stroke-width`](stroke-width.md)
