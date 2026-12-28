---
description: Свойство marker-mid указывает маркер, который рисуется на промежуточных вершинах пути элемента.
---

# marker-mid

Свойство **`marker-mid`** указывает маркер, который рисуется на промежуточных вершинах пути элемента, то есть на каждой вершине между начальной и конечной. Маркер должен быть определён SVG-элементом `<marker>` и может задаваться только значением `<url>`. Значение CSS-свойства перекрывает атрибут `marker-mid` в SVG.

Направление каждого маркера определяется как среднее между направлением в конце предыдущего сегмента пути и направлением в начале следующего сегмента. Это можно представить как векторное произведение векторов двух направлений пути.

!!!note "Примечание"

	Свойство `marker-mid` действует только на элементы, которые могут использовать SVG-маркеры.

## Синтаксис

```css
marker-mid: none;
marker-mid: url("markers.svg#arrow");

/* Общие значения */
marker-mid: inherit;
marker-mid: initial;
marker-mid: revert;
marker-mid: revert-layer;
marker-mid: unset;
```

### Значения

`none`

: На промежуточных вершинах пути маркеры не рисуются.

`<marker-ref>`

: Значение `<url>`, которое ссылается на маркер, заданный SVG-элементом `<marker>`. Этот маркер рисуется на каждой промежуточной вершине пути. Если ссылка недействительна, маркеры на промежуточных вершинах не рисуются.

## Спецификации

-   [Scalable Vector Graphics (SVG) 2](https://w3c.github.io/svgwg/svg2-draft/painting.html#MarkerMidProperty)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.marker-mid"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg viewBox="0 0 240 120" xmlns="http://www.w3.org/2000/svg">
    	<defs>
    		<marker
    			id="triangle"
    			viewBox="0 0 10 10"
    			markerWidth="10"
    			markerHeight="10"
    			refX="1"
    			refY="5"
    			markerUnits="strokeWidth"
    			orient="auto">
    			<path d="M 0 0 L 10 5 L 0 10 z" fill="red" />
    		</marker>
    	</defs>
    	<polyline
    		id="test"
    		fill="none"
    		stroke="black"
    		points="20,100 40,60 70,80 100,20 130,10 150,10 170,20 170,100 120,100" />
    </svg>
    ```

=== "CSS"

    ```css
    polyline#test {
    	marker-mid: url("#triangle");
    }
    ```

## Ссылки

-   Свойство [`marker-mid`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/marker-mid) <sup><small>MDN</small></sup>
-   [`marker-start`](marker-start.md)
-   [`marker-end`](marker-end.md)
-   [`marker`](marker.md)
