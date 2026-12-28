---
description: Свойство stroke-width задаёт толщину обводки SVG-фигуры.
---

# stroke-width

Свойство **`stroke-width`** задаёт толщину обводки SVG-фигуры. Если свойство задано, оно перекрывает атрибут `stroke-width` элемента.

Свойство применяется к любой SVG-фигуре или текстовому элементу. Поскольку оно наследуется, его можно задать, например, на `<g>`. Если вычисленное значение равно нулю, обводка не рисуется.

## Синтаксис

```css
/* Длины и проценты */
stroke-width: 0%;
stroke-width: 1.414px;

/* Общие значения */
stroke-width: inherit;
stroke-width: initial;
stroke-width: revert;
stroke-width: revert-layer;
stroke-width: unset;
```

### Значения

`<length>`

: Пиксели обрабатываются так же, как SVG-единицы, а длины на основе шрифта, например `em`, вычисляются относительно SVG-размера текста элемента. Действие других единиц длины может зависеть от браузера.

`<percentage>`

: Проценты относятся к нормализованной диагонали текущего SVG-viewport, которая вычисляется как √(width² + height²) / √2.

`<number>`

: Число SVG-единиц, размер которых задаёт текущее пространство единиц.

## Спецификации

-   [CSS Fill and Stroke Module Level 3](https://drafts.csswg.org/fill-stroke-3/#stroke-width)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.stroke-width"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg viewBox="0 0 39 30" xmlns="http://www.w3.org/2000/svg">
    	<g stroke="black" stroke-width="1" fill="none">
    		<path d="M1,5 l7,-3 l7,3 m2,0 l3.5,-3 l3.5,3 m2,0 l2,-3 l2,3 m2,0 l0.75,-3 l0.75,3 m2,0 l0.5,-3 l0.5,3" />
    		<path d="M1,8 l7,-3 l7,3 m2,0 l3.5,-3 l3.5,3 m2,0 l2,-3 l2,3 m2,0 l0.75,-3 l0.75,3 m2,0 l0.5,-3 l0.5,3" />
    		<path d="M1,14 l7,-3 l7,3 m2,0 l3.5,-3 l3.5,3 m2,0 l2,-3 l2,3 m2,0 l0.75,-3 l0.75,3 m2,0 l0.5,-3 l0.5,3" />
    		<path d="M1,18 l7,-3 l7,3 m2,0 l3.5,-3 l3.5,3 m2,0 l2,-3 l2,3 m2,0 l0.75,-3 l0.75,3 m2,0 l0.5,-3 l0.5,3" />
    		<path d="M1,26 l7,-3 l7,3 m2,0 l3.5,-3 l3.5,3 m2,0 l2,-3 l2,3 m2,0 l0.75,-3 l0.75,3 m2,0 l0.5,-3 l0.5,3" />
    	</g>
    </svg>
    ```

=== "CSS"

    ```css
    path:nth-child(1) {
    	stroke-width: 0.25;
    }
    path:nth-child(2) {
    	stroke-width: 0.25px;
    }
    path:nth-child(3) {
    	stroke-width: 1;
    }
    path:nth-child(4) {
    	stroke-width: 1px;
    }
    path:nth-child(5) {
    	stroke-width: 5%;
    }
    ```

Числовые значения и значения в пикселях в этом примере дают одинаковую толщину. Значение `5%` задаёт толщину, равную пяти процентам длины диагонали SVG-viewport.

## Ссылки

-   Свойство [`stroke-width`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/stroke-width) <sup><small>MDN</small></sup>
-   [`stroke`](stroke.md)
-   [`stroke-dasharray`](stroke-dasharray.md)
-   [`stroke-linecap`](stroke-linecap.md)
-   [`stroke-linejoin`](stroke-linejoin.md)
-   [`vector-effect`](vector-effect.md)
