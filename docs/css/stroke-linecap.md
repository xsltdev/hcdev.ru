---
description: Свойство stroke-linecap задаёт форму концов открытых подотрезков незамкнутой обводки SVG-элементов.
---

# stroke-linecap

Свойство **`stroke-linecap`** задаёт форму, которая используется на концах открытых подотрезков незамкнутой обводки SVG-элементов. Если свойство задано, оно перекрывает атрибут `stroke-linecap` элемента.

Свойство применяется к SVG-фигурам с незамкнутой обводкой и к текстовым элементам. Поскольку оно наследуется, его можно задать, например, на `<g>`.

## Синтаксис

```css
/* Ключевые слова */
stroke-linecap: butt;
stroke-linecap: round;
stroke-linecap: square;

/* Общие значения */
stroke-linecap: inherit;
stroke-linecap: initial;
stroke-linecap: revert;
stroke-linecap: revert-layer;
stroke-linecap: unset;
```

### Значения

`butt`

: Обводка каждого подотрезка не выходит за две конечные точки. На подотрезке нулевой длины путь не рисуется. Это значение по умолчанию.

`round`

: На конце каждого подотрезка обводка продолжается полукругом с диаметром, равным толщине обводки. На подотрезке нулевой длины обводка представляет собой полный круг с центром в точке подотрезка.

`square`

: На конце каждого подотрезка обводка продолжается прямоугольником шириной в половину толщины обводки и высотой, равной толщине обводки. На подотрезке нулевой длины обводка представляет собой квадрат со стороной, равной толщине обводки, с центром в точке подотрезка.

## Спецификации

-   [CSS Fill and Stroke Module Level 3](https://drafts.csswg.org/fill-stroke-3/#stroke-linecap)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.stroke-linecap"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg viewBox="0 0 100 50" width="500" height="250">
    	<rect x="10" y="5" width="80" height="30" fill="#dddddd" />
    	<g stroke="dodgerblue" stroke-width="7">
    		<path d="M 10,10 h 80" />
    		<path d="M 10,20 h 80" />
    		<path d="M 10,30 h 80" />
    	</g>
    </svg>
    ```

=== "CSS"

    ```css
    path:nth-of-type(1) {
    	stroke-linecap: butt;
    }
    path:nth-of-type(2) {
    	stroke-linecap: square;
    }
    path:nth-of-type(3) {
    	stroke-linecap: round;
    }
    ```

Первый путь с `butt` заканчивается ровно в конечных точках. Второй с `square` визуально длиннее: каждый квадратный конец добавляет половину толщины обводки. Третий с `round` тоже выглядит длиннее, но концы полукруглые.

## Ссылки

-   Свойство [`stroke-linecap`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/stroke-linecap) <sup><small>MDN</small></sup>
-   [`stroke-dasharray`](stroke-dasharray.md)
-   [`stroke-dashoffset`](stroke-dashoffset.md)
-   [`stroke-linejoin`](stroke-linejoin.md)
-   [`stroke-miterlimit`](stroke-miterlimit.md)
-   [`stroke-opacity`](stroke-opacity.md)
-   [`stroke-width`](stroke-width.md)
-   [`stroke`](stroke.md)
