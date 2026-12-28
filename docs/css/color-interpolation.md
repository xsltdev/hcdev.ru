---
description: Свойство color-interpolation задаёт цветовое пространство для интерполяции в SVG-элементах linearGradient и radialGradient.
---

# color-interpolation

Свойство **`color-interpolation`** используется в SVG и задаёт цветовое пространство для элементов `<linearGradient>` и `<radialGradient>`.

## Синтаксис

```css
/* Ключевые слова */
color-interpolation: auto;
color-interpolation: sRGB;
color-interpolation: linearRGB;
```

### Значения

`auto`

: Браузер может выбрать пространство `sRGB` или `linearRGB`. Автор не требует конкретного пространства интерполяции.

`sRGB`

: Интерполяция выполняется в пространстве sRGB. Это начальное значение, если свойство не задано.

`linearRGB`

: Интерполяция выполняется в линеаризованном RGB-пространстве, описанном в спецификации sRGB.

## Спецификации

-   [Scalable Vector Graphics (SVG) 2](https://w3c.github.io/svgwg/svg2-draft/painting.html#ColorInterpolationProperty)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.color-interpolation"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg width="450" height="70">
    	<title>Без свойства color-interpolation</title>
    	<defs>
    		<linearGradient id="sRGB">
    			<stop offset="0%" stop-color="white" />
    			<stop offset="25%" stop-color="blue" />
    			<stop offset="50%" stop-color="white" />
    			<stop offset="75%" stop-color="red" />
    			<stop offset="100%" stop-color="white" />
    		</linearGradient>
    	</defs>
    	<rect x="0" y="0" width="400" height="40" fill="url(#sRGB)" stroke="black" />
    	<text x="0" y="60" font-family="courier" font-size="16">
    		без color-interpolation
    	</text>
    </svg>

    <svg width="450" height="70">
    	<title>color-interpolation: linearRGB</title>
    	<defs>
    		<linearGradient id="linearRGB">
    			<stop offset="0%" stop-color="white" />
    			<stop offset="25%" stop-color="blue" />
    			<stop offset="50%" stop-color="white" />
    			<stop offset="75%" stop-color="red" />
    			<stop offset="100%" stop-color="white" />
    		</linearGradient>
    	</defs>
    	<rect
    		x="0"
    		y="0"
    		width="400"
    		height="40"
    		fill="url(#linearRGB)"
    		stroke="black" />
    	<text x="0" y="60" font-family="courier" font-size="16">
    		color-interpolation: linearRGB
    	</text>
    </svg>
    ```

=== "CSS"

    ```css
    svg {
    	display: block;
    }

    #linearRGB {
    	color-interpolation: linearRGB;
    }
    ```

В первом градиенте интерполяция идёт в `sRGB` по умолчанию, во втором — в `linearRGB`.

## Ссылки

-   Свойство [`color-interpolation`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/color-interpolation) <sup><small>MDN</small></sup>
-   [`color-interpolation-filters`](color-interpolation-filters.md)
-   [`color`](color.md)
