---
description: Свойство marker-end указывает маркер, который рисуется на последней вершине пути элемента.
---

# marker-end

Свойство **`marker-end`** указывает маркер, который рисуется на последней вершине пути элемента, то есть на его конечной вершине. Маркер должен быть определён SVG-элементом `<marker>` и может задаваться только значением `<url>`. Значение CSS-свойства перекрывает атрибут `marker-end` в SVG.

У многих фигур, поддерживающих маркеры, первая и последняя вершины совпадают: например, это верхний левый угол `<rect>`. Если в такой фигуре заданы и начальный, и конечный маркеры, в этой точке рисуются оба маркера, хотя они могут смотреть в разные стороны.

!!!note "Примечание"

	Свойство `marker-end` действует только на элементы, которые могут использовать SVG-маркеры.

## Синтаксис

```css
marker-end: none;
marker-end: url("markers.svg#arrow");

/* Общие значения */
marker-end: inherit;
marker-end: initial;
marker-end: revert;
marker-end: revert-layer;
marker-end: unset;
```

### Значения

`none`

: На последней вершине пути маркера не будет.

`<marker-ref>`

: Значение `<url>`, которое ссылается на маркер, заданный SVG-элементом `<marker>`. Этот маркер рисуется на последней вершине пути. Если ссылка недействительна, маркер на конечной вершине не рисуется.

## Спецификации

-   [Scalable Vector Graphics (SVG) 2](https://w3c.github.io/svgwg/svg2-draft/painting.html#MarkerEndProperty)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.marker-end"></bndby-browser-compat>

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
    	marker-end: url("#triangle");
    }
    ```

## Ссылки

-   Свойство [`marker-end`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/marker-end) <sup><small>MDN</small></sup>
-   [`marker-start`](marker-start.md)
-   [`marker-mid`](marker-mid.md)
-   [`marker`](marker.md)
