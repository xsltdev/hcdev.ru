---
description: Свойство shape-rendering подсказывает средству отрисовки, чем жертвовать при отрисовке SVG-фигур: скоростью, чёткостью краёв или геометрической точностью.
---

# shape-rendering

Свойство **`shape-rendering`** подсказывает средству отрисовки, какие компромиссы допустимы при отрисовке фигур: путей, окружностей, прямоугольников и других. Оно действует только на элементы `<circle>`, `<ellipse>`, `<line>`, `<path>`, `<polygon>`, `<polyline>` и `<rect>`. Если свойство задано явно, его значение перекрывает атрибут `shape-rendering` элемента.

## Синтаксис

```css
shape-rendering: auto;
shape-rendering: crispEdges;
shape-rendering: geometricPrecision;
shape-rendering: optimizeSpeed;

/* Общие значения */
shape-rendering: inherit;
shape-rendering: initial;
shape-rendering: revert;
shape-rendering: revert-layer;
shape-rendering: unset;
```

### Значения

`auto`

: Браузер балансирует скорость, чёткость краёв и геометрическую точность, при этом геометрическая точность важнее скорости и чёткости краёв.

`crispEdges`

: Браузер делает упор на контраст краёв, а не на геометрическую точность или скорость. Итоговая отрисовка, скорее всего, обойдётся без сглаживания. Положение и толщина линий могут быть скорректированы так, чтобы края совпадали с пикселями устройства.

`geometricPrecision`

: Браузер делает упор на геометрическую точность, а не на скорость или чёткость краёв. Итоговая отрисовка может использовать сглаживание.

`optimizeSpeed`

: Браузер делает упор на скорость отрисовки, а не на геометрическую точность или чёткость краёв. Итоговая отрисовка, скорее всего, обойдётся без сглаживания.

## Спецификации

-   [Scalable Vector Graphics (SVG) 2](https://w3c.github.io/svgwg/svg2-draft/painting.html#ShapeRendering)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.shape-rendering"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 120">
    	<ellipse cx="50" cy="60" rx="40" ry="60" />
    	<ellipse cx="150" cy="60" rx="40" ry="60" />
    	<ellipse cx="250" cy="60" rx="40" ry="60" />
    	<ellipse cx="350" cy="60" rx="40" ry="60" />
    </svg>
    ```

=== "CSS"

    ```css
    ellipse:nth-of-type(1) {
    	shape-rendering: crispEdges;
    }
    ellipse:nth-of-type(2) {
    	shape-rendering: geometricPrecision;
    }
    ellipse:nth-of-type(3) {
    	shape-rendering: optimizeSpeed;
    }
    ellipse:nth-of-type(4) {
    	shape-rendering: auto;
    }
    ```

Первый и третий эллипсы чаще показывают зубчатые края, второй обычно выглядит более гладким. Вид четвёртого зависит от компромиссов конкретного браузера.

## Ссылки

-   Свойство [`shape-rendering`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/shape-rendering) <sup><small>MDN</small></sup>
-   [`image-rendering`](image-rendering.md)
-   [`text-rendering`](text-rendering.md)
