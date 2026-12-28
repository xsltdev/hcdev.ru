---
description: Свойство stop-color задаёт цвет контрольной точки SVG-градиента в элементе stop.
---

# stop-color

Свойство **`stop-color`** задаёт цвет контрольной точки SVG-градиента в элементе `<stop>`. Если свойство задано, оно перекрывает атрибут `stop-color` элемента.

!!!note "Примечание"

	Свойство `stop-color` применяется только к элементам `<stop>`, вложенным в `<svg>`. На другие SVG-, HTML- и псевдоэлементы оно не действует.

## Синтаксис

```css
/* Значения <color> */
stop-color: red;
stop-color: hsl(120deg 75% 25% / 60%);
stop-color: currentColor;

/* Общие значения */
stop-color: inherit;
stop-color: initial;
stop-color: revert;
stop-color: revert-layer;
stop-color: unset;
```

### Значения

`<color>`

: Цвет заливки контрольной точки. Допустимо любое корректное CSS-значение [`<color>`](color.md).

## Спецификации

-   [Scalable Vector Graphics (SVG) 2](https://w3c.github.io/svgwg/svg2-draft/pservers.html#StopColorProperty)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.stop-color"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg viewBox="0 0 264 100" xmlns="http://www.w3.org/2000/svg">
    	<defs>
    		<linearGradient id="myGradient1">
    			<stop offset="25%" stop-color="black" />
    			<stop offset="40%" stop-color="white" />
    			<stop offset="60%" stop-color="white" />
    			<stop offset="75%" stop-color="#333333" />
    		</linearGradient>
    		<linearGradient id="myGradient2">
    			<stop offset="25%" stop-color="black" />
    			<stop offset="40%" stop-color="white" />
    			<stop offset="60%" stop-color="white" />
    			<stop offset="75%" stop-color="#333333" />
    		</linearGradient>
    	</defs>
    	<rect x="2" y="10" width="80" height="80" fill="url('#myGradient1')" />
    	<rect x="92" y="10" width="80" height="80" fill="url('#myGradient2')" />
    </svg>
    ```

=== "CSS"

    ```css
    rect {
    	stroke: #333333;
    	stroke-width: 1px;
    }

    #myGradient1 {
    	stop:first-of-type {
    		stop-color: #66ccff;
    	}
    	stop:last-of-type {
    		stop-color: #f4aab9;
    	}
    }

    #myGradient2 {
    	stop:first-of-type {
    		stop-color: yellow;
    	}
    	stop:last-of-type {
    		stop-color: purple;
    	}
    }
    ```

CSS-свойство `stop-color` перекрывает одноимённый атрибут у первой и последней контрольных точек градиента.

## Ссылки

-   Свойство [`stop-color`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/stop-color) <sup><small>MDN</small></sup>
-   [`stop-opacity`](stop-opacity.md)
-   [`color`](color.md)
-   [`opacity`](opacity.md)
