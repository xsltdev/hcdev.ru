---
description: Свойство fill-opacity задаёт непрозрачность заливки SVG-фигур и текста, не затрагивая обводку.
---

# fill-opacity

Свойство **`fill-opacity`** задаёт непрозрачность операции заливки (цвет, градиент, узор и так далее) для SVG-фигур и текстовых элементов. Свойство влияет только на заливку `fill` и не меняет обводку. Если свойство задано, оно перекрывает атрибут `fill-opacity`.

!!!note "Примечание"

	Свойство `fill-opacity` применяется только к элементам `<circle>`, `<ellipse>`, `<path>`, `<polygon>`, `<polyline>`, `<rect>`, `<text>`, `<textPath>` и `<tspan>`, вложенным в `<svg>`.

## Синтаксис

```css
/* Числовые и процентные значения */
fill-opacity: 0.2;
fill-opacity: 20%;

/* Общие значения */
fill-opacity: inherit;
fill-opacity: initial;
fill-opacity: revert;
fill-opacity: revert-layer;
fill-opacity: unset;
```

### Значения

`number`

: Число от `0` до `1` включительно.

`percentage`

: Процент от `0%` до `100%` включительно.

При `0` или `0%` заливка полностью прозрачна. При `1` или `100%` она полностью непрозрачна. Промежуточные значения делают заливку полупрозрачной, и содержимое позади элемента остаётся видимым.

## Спецификации

-   [CSS Fill and Stroke Module Level 3](https://drafts.csswg.org/fill-stroke-3/#fill-opacity)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.fill-opacity"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg viewBox="0 0 100 150" xmlns="http://www.w3.org/2000/svg">
    	<rect x="10" y="10" width="30" height="30" fill-opacity="1" />
    	<rect x="60" y="10" rx="10" ry="10" width="30" height="30" fill-opacity="1" />
    	<circle cx="25" cy="75" r="20" fill-opacity="1" />
    	<ellipse cx="75" cy="75" rx="20" ry="10" fill-opacity="1" />
    	<line x1="50" x2="90" y1="40" y2="60" stroke="black" stroke-width="5" />
    	<polyline
    		points="60 90 65 100 70 95 75 110 80 105 85 120 90 115 95 130 100 125"
    		fill-opacity="1" />
    	<path d="M20,130 Q40,105 50,130 T90,130" fill-opacity="1" />
    </svg>
    ```

=== "CSS"

    ```css
    svg > * {
    	fill: black;
    }
    rect:last-of-type {
    	fill-opacity: 0.1;
    }
    circle {
    	fill-opacity: 0.6;
    }
    ellipse {
    	fill-opacity: 40%;
    }
    line {
    	fill-opacity: 10%;
    }
    polyline {
    	fill-opacity: 50%;
    }
    path {
    	fill-opacity: 0.5;
    }

    circle,
    ellipse {
    	stroke: black;
    	stroke-width: 3px;
    }
    ```

Полностью непрозрачны только первый прямоугольник и линия. Первый прямоугольник не совпадает ни с одним селектором. У линии нет заливки, поэтому `fill-opacity` на неё не действует, а обводка круга и эллипса остаётся непрозрачной.

## Ссылки

-   Свойство [`fill-opacity`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/fill-opacity) <sup><small>MDN</small></sup>
-   [`fill`](fill.md)
-   [`fill-rule`](fill-rule.md)
-   [`opacity`](opacity.md)
