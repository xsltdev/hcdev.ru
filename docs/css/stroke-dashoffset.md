---
description: Свойство stroke-dashoffset задаёт смещение начальной точки рисунка штрихов обводки SVG-элемента.
---

# stroke-dashoffset

Свойство **`stroke-dashoffset`** задаёт смещение начальной точки отрисовки рисунка штрихов, связанного с SVG-элементом. Если свойство задано, оно перекрывает атрибут `stroke-dashoffset` элемента.

Свойство применяется к любой SVG-фигуре или текстовому элементу, а поскольку оно наследуется, его можно задать, например, на `<g>`.

## Синтаксис

```css
/* Ключевое слово */
stroke-dashoffset: none;

/* Длины и проценты */
stroke-dashoffset: 2;
stroke-dashoffset: 2px;
stroke-dashoffset: 2%;

/* Общие значения */
stroke-dashoffset: inherit;
stroke-dashoffset: initial;
stroke-dashoffset: revert;
stroke-dashoffset: revert-layer;
stroke-dashoffset: unset;
```

### Значения

`<number>`

: Число SVG-единиц. Значение, отличное от `0`, переносит начальную точку с начала рисунка штрихов в другую точку внутри него. Положительные значения визуально сдвигают рисунок штрихов и промежутков _назад_, отрицательные — _вперёд_.

`<length>`

: Пиксели обрабатываются так же, как SVG-единицы, а длины на основе шрифта, например `em`, вычисляются относительно SVG-размера текста элемента. Эффект сдвига такой же, как у числовых значений.

`<percentage>`

: Проценты относятся к нормализованной диагонали текущего SVG-viewport, а не к общей длине пути обводки. Отрицательные значения недопустимы.

## Спецификации

-   [CSS Fill and Stroke Module Level 3](https://drafts.csswg.org/fill-stroke-3/#stroke-dashoffset)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.stroke-dashoffset"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg viewBox="0 0 100 50" width="500" height="250">
    	<rect x="10" y="5" width="80" height="30" fill="#eeeeee" />
    	<g stroke="dodgerblue" stroke-width="2" stroke-dasharray="20,3">
    		<path d="M 10,10 h 80" />
    		<path d="M 10,15 h 80" />
    		<path d="M 10,20 h 80" />
    		<path d="M 10,25 h 80" />
    		<path d="M 10,30 h 80" />
    	</g>
    </svg>
    ```

=== "CSS"

    ```css
    path:nth-of-type(1) {
    	stroke-dashoffset: 0;
    }
    path:nth-of-type(2) {
    	stroke-dashoffset: -5;
    }
    path:nth-of-type(3) {
    	stroke-dashoffset: 5;
    }
    path:nth-of-type(4) {
    	stroke-dashoffset: 5px;
    }
    path:nth-of-type(5) {
    	stroke-dashoffset: 5%;
    }
    ```

Нулевое смещение оставляет рисунок как есть. Отрицательное смещение `-5` сдвигает рисунок вперёд, положительное `5` — назад. Значение `5px` действует так же, как `5`. Процент `5%` считается от диагонали SVG-viewport.

## Ссылки

-   Свойство [`stroke-dashoffset`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/stroke-dashoffset) <sup><small>MDN</small></sup>
-   [`stroke-dasharray`](stroke-dasharray.md)
-   [`stroke`](stroke.md)
