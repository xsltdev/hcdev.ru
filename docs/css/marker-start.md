---
description: Свойство marker-start указывает маркер, который рисуется на первой вершине пути элемента.
---

# marker-start

Свойство **`marker-start`** указывает маркер, который рисуется на первой вершине пути элемента, то есть на его начальной вершине. Маркер должен быть определён SVG-элементом `<marker>` и может задаваться только значением `<url>`. Значение CSS-свойства перекрывает атрибут `marker-start` в SVG.

У многих фигур, поддерживающих маркеры, первая и последняя вершины совпадают: например, это верхний левый угол `<rect>`. Если в такой фигуре заданы и начальный, и конечный маркеры, в этой точке рисуются оба маркера, хотя они могут смотреть в разные стороны.

!!!note "Примечание"

	Свойство `marker-start` действует только на элементы, которые могут использовать SVG-маркеры.

## Синтаксис

```css
marker-start: none;
marker-start: url("markers.svg#arrow");

/* Общие значения */
marker-start: inherit;
marker-start: initial;
marker-start: revert;
marker-start: revert-layer;
marker-start: unset;
```

### Значения

`none`

: На первой вершине пути маркера не будет.

`<marker-ref>`

: Значение `<url>`, которое ссылается на маркер, заданный SVG-элементом `<marker>`. Этот маркер рисуется на первой вершине пути. Если ссылка недействительна, маркер на начальной вершине не рисуется.

## Спецификации

-   [Scalable Vector Graphics (SVG) 2](https://w3c.github.io/svgwg/svg2-draft/painting.html#MarkerStartProperty)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.marker-start"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg">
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
    		points="20,100 40,60 70,80 100,20" />
    </svg>
    ```

=== "CSS"

    ```css
    polyline#test {
    	marker-start: url("#triangle");
    }
    ```

## Ссылки

-   Свойство [`marker-start`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/marker-start) <sup><small>MDN</small></sup>
-   [`marker-mid`](marker-mid.md)
-   [`marker-end`](marker-end.md)
-   [`marker`](marker.md)
