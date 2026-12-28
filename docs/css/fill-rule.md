---
description: Свойство fill-rule определяет, какие части сложной SVG-фигуры считаются внутренними и подлежат заливке.
---

# fill-rule

Свойство **`fill-rule`** задаёт правило, по которому определяется, какие части холста SVG-фигуры входят внутрь фигуры и заливаются. Если свойство задано, оно перекрывает атрибут `fill-rule`.

Для простых фигур без пересечений, например круга, граница «внутри» очевидна. У сложных фигур с пересекающимися путями или вложенными контурами неочевидно, какие участки заливать свойством [`fill`](fill.md).

!!!note "Примечание"

	Свойство `fill-rule` применяется только к элементам `<path>`, `<polygon>`, `<polyline>`, `<text>`, `<textPath>` и `<tspan>`, вложенным в `<svg>`.

## Синтаксис

```css
/* Ключевые слова */
fill-rule: evenodd;
fill-rule: nonzero;

/* Общие значения */
fill-rule: inherit;
fill-rule: initial;
fill-rule: revert;
fill-rule: revert-layer;
fill-rule: unset;
```

### Значения

`nonzero`

: Из каждой точки фигуры проводится луч в случайном направлении за внешние края. Счётчик начинается с нуля: прибавляется единица, если сегмент пути пересекает луч слева направо, и вычитается единица, если справа налево. Если итог равен нулю, точка снаружи, иначе внутри.

`evenodd`

: Из точки проводится луч в случайном направлении и считается число пересечений с сегментами пути. Если число нечётное, точка внутри; если чётное, снаружи. Ноль считается чётным.

## Спецификации

-   [CSS Fill and Stroke Module Level 3](https://drafts.csswg.org/fill-stroke-3/#fill-rule)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.fill-rule"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg viewBox="0 0 220 120" xmlns="http://www.w3.org/2000/svg">
    	<polygon
    		points="180,10 150,100 220,40 140,40 210,100"
    		stroke="red"
    		fill-rule="evenodd" />
    	<path
    		d="M 10,5 l 90,0 -80,80 0,-60 80,80 -90,0 z"
    		stroke="red"
    		fill-rule="nonzero" />
    </svg>
    <svg viewBox="0 0 220 120" xmlns="http://www.w3.org/2000/svg">
    	<polygon
    		points="180,10 150,100 220,40 140,40 210,100"
    		stroke="red"
    		fill-rule="evenodd" />
    	<path
    		d="M 10,5 l 90,0 -80,80 0,-60 80,80 -90,0 z"
    		stroke="red"
    		fill-rule="nonzero" />
    </svg>
    <svg viewBox="0 0 220 120" xmlns="http://www.w3.org/2000/svg">
    	<polygon
    		points="180,10 150,100 220,40 140,40 210,100"
    		stroke="red"
    		fill-rule="evenodd" />
    	<path
    		d="M 10,5 l 90,0 -80,80 0,-60 80,80 -90,0 z"
    		stroke="red"
    		fill-rule="nonzero" />
    </svg>
    ```

=== "CSS"

    ```css
    svg:nth-of-type(2) > * {
    	fill-rule: nonzero;
    }
    svg:nth-of-type(3) > * {
    	fill-rule: evenodd;
    }
    ```

При `nonzero` «внутри» оказывается вся фигура. При `evenodd` часть области остаётся пустой. CSS перекрывает значения атрибутов во втором и третьем SVG.

## Ссылки

-   Свойство [`fill-rule`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/fill-rule) <sup><small>MDN</small></sup>
-   [`fill`](fill.md)
-   [`fill-opacity`](fill-opacity.md)
