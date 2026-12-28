---
description: Свойство fill задаёт, чем заливается внутренность SVG-фигур и текст SVG.
---

# fill

Свойство **`fill`** задаёт, как заливаются текст SVG и внутренняя область SVG-фигур. Если свойство задано, оно перекрывает атрибут `fill` элемента.

Области внутри контура фигуры или текста закрашиваются. Что считать «внутри», не всегда очевидно: пути могут пересекаться. Такие случаи уточняет свойство [`fill-rule`](fill-rule.md).

Если подпути открыты, `fill` закрывает путь перед заливкой, как если бы была команда закрытия контура. Поэтому заливка применяется к открытым подпутям в `path` и к элементам `polyline`.

!!!note "Примечание"

	Свойство `fill` применяется только к элементам `<circle>`, `<ellipse>`, `<path>`, `<polygon>`, `<polyline>`, `<rect>`, `<text>`, `<textPath>` и `<tspan>`, вложенным в `<svg>`.

## Синтаксис

```css
/* Ключевые слова */
fill: none;
fill: context-fill;
fill: context-stroke;

/* Значения <color> */
fill: red;
fill: hsl(120deg 75% 25% / 60%);

/* Значения <url> */
fill: url("#gradientElementID");
fill: url("star.png");

/* <url> с запасным значением */
fill: url("#gradientElementID") blue;
fill: url("star.png") none;

/* Общие значения */
fill: inherit;
fill: initial;
fill: revert;
fill: revert-layer;
fill: unset;
```

### Значения

`none`

: Заливка не рисуется; области внутри обводки, если она есть, прозрачны.

`context-fill`

: Использует значение заливки `fill` контекстного элемента.

`context-stroke`

: Использует значение обводки `stroke` контекстного элемента.

`<color>`

: Цвет заливки — любое допустимое CSS-значение `<color>`.

`<url>`

: Ссылка на сервер отрисовки SVG, например `<linearGradient>`, `<radialGradient>` или `<pattern>`. После ссылки можно указать `<color>` или `none` как запасное значение, если ресурс не найден.

## Спецификации

-   [Scalable Vector Graphics (SVG) 2](https://w3c.github.io/svgwg/svg2-draft/painting.html#FillProperty)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.fill"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg viewBox="0 0 220 120" xmlns="http://www.w3.org/2000/svg">
    	<path
    		d="M 10,5 l 90,0 -80,80 0,-60 80,80 -90,0 z"
    		stroke="#666666"
    		fill="black" />
    	<polygon
    		points="180,10 150,100 220,40 140,40 210,100"
    		stroke="#666666"
    		fill="black" />
    </svg>
    ```

=== "CSS"

    ```css
    path {
    	fill: red;
    }
    polygon {
    	fill: hsl(0deg 100% 50% / 60%);
    }
    ```

CSS-свойство `fill` перекрывает атрибут: обе фигуры заливаются красным, у многоугольника заливка полупрозрачная.

## Ссылки

-   Свойство [`fill`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/fill) <sup><small>MDN</small></sup>
-   [`fill-opacity`](fill-opacity.md)
-   [`fill-rule`](fill-rule.md)
-   [`opacity`](opacity.md)
-   [`color`](color.md)
