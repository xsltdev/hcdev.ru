---
description: Свойство stroke-dasharray задаёт рисунок штрихов и промежутков обводки SVG-фигуры.
---

# stroke-dasharray

Свойство **`stroke-dasharray`** задаёт рисунок штрихов и промежутков, которым рисуется обводка SVG-фигуры. Если свойство задано, оно перекрывает атрибут `stroke-dasharray` элемента.

Свойство применяется к любой SVG-фигуре или текстовому элементу, а поскольку оно наследуется, его можно задать, например, на `<g>`, и оно подействует на обводки потомков.

## Синтаксис

```css
/* Ключевое слово */
stroke-dasharray: none;

/* Числа, длины и проценты */
stroke-dasharray: 2px, 5px;
stroke-dasharray: 20%, 50%;
stroke-dasharray: 2, 5;

/* Следующие два правила эквивалентны */
stroke-dasharray: 2, 5, 3;
stroke-dasharray: 2, 5, 3, 2, 5, 3;

/* Общие значения */
stroke-dasharray: inherit;
stroke-dasharray: initial;
stroke-dasharray: revert;
stroke-dasharray: revert-layer;
stroke-dasharray: unset;
```

### Значения

Значение — список чисел, длин и/или процентов, разделённых запятыми и/или пробелами, которые задают длины чередующихся штрихов и промежутков, либо ключевое слово `none`. Если указано нечётное число значений, весь список повторяется, чтобы получилось чётное число значений.

`none`

: Обводка рисуется без штрихов. Это значение по умолчанию.

`<number>`

: Число SVG-единиц, размер которых задаёт текущее пространство единиц. Отрицательные значения недопустимы.

`<length>`

: Пиксели обрабатываются так же, как SVG-единицы, а длины на основе шрифта, например `em`, вычисляются относительно SVG-размера текста элемента. Действие других единиц длины может зависеть от браузера. Отрицательные значения недопустимы.

`<percentage>`

: Проценты относятся к нормализованной диагонали текущего SVG-viewport, которая вычисляется как √(width² + height²) / √2. Отрицательные значения недопустимы.

## Спецификации

-   [CSS Fill and Stroke Module Level 3](https://drafts.csswg.org/fill-stroke-3/#stroke-dasharray)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.stroke-dasharray"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg viewBox="0 0 100 50" width="500" height="250">
    	<rect
    		x="10"
    		y="10"
    		width="80"
    		height="30"
    		fill="none"
    		stroke="red"
    		stroke-width="2" />
    </svg>
    ```

=== "CSS"

    ```css
    rect {
    	stroke-dasharray: 10 5;
    }
    ```

Штрих длиной десять единиц чередуется с промежутком в пять единиц, поэтому промежутки вдвое короче штрихов.

## Ссылки

-   Свойство [`stroke-dasharray`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/stroke-dasharray) <sup><small>MDN</small></sup>
-   [`stroke-dashoffset`](stroke-dashoffset.md)
-   [`stroke-linecap`](stroke-linecap.md)
-   [`stroke-linejoin`](stroke-linejoin.md)
-   [`stroke-miterlimit`](stroke-miterlimit.md)
-   [`stroke-opacity`](stroke-opacity.md)
-   [`stroke-width`](stroke-width.md)
-   [`stroke`](stroke.md)
