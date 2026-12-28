---
description: Свойство stop-opacity задаёт непрозрачность контрольной точки цвета в SVG-градиенте.
---

# stop-opacity

Свойство **`stop-opacity`** задаёт непрозрачность контрольной точки цвета в элементе `<stop>` SVG-градиента. Если свойство задано, оно перекрывает атрибут `stop-opacity` элемента.

Значение влияет на альфа-канал [`stop-color`](stop-color.md): оно может сделать цвет контрольной точки прозрачнее, но не может сделать его непрозрачнее, чем задано в `stop-color`.

!!!note "Примечание"

	Свойство `stop-opacity` применяется только к элементам `<stop>`, вложенным в `<svg>`. На другие SVG-, HTML- и псевдоэлементы оно не действует.

## Синтаксис

```css
/* Числовые и процентные значения */
stop-opacity: 0.2;
stop-opacity: 20%;

/* Общие значения */
stop-opacity: inherit;
stop-opacity: initial;
stop-opacity: revert;
stop-opacity: revert-layer;
stop-opacity: unset;
```

### Значения

`<opacity-value>` задаётся числом или процентом и обозначает непрозрачность элемента `<stop>`.

`number`

: Число от `0` до `1` включительно.

`percentage`

: Процент от `0%` до `100%` включительно.

При `0` или `0%` контрольная точка полностью прозрачна. При `1` или `100%` используется полная непрозрачность значения `stop-color`, которое само может быть частично прозрачным.

## Спецификации

-   [Scalable Vector Graphics (SVG) 2](https://w3c.github.io/svgwg/svg2-draft/pservers.html#StopOpacityProperty)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.stop-opacity"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg viewBox="0 0 250 120" xmlns="http://www.w3.org/2000/svg">
    	<defs>
    		<linearGradient id="myGradient1">
    			<stop offset="5%" stop-color="#66ccff" stop-opacity="1" />
    			<stop offset="50%" stop-color="#fefefe" stop-opacity="1" />
    			<stop offset="95%" stop-color="#f4aab9" stop-opacity="1" />
    		</linearGradient>
    		<linearGradient id="myGradient2">
    			<stop offset="5%" stop-color="#66ccff" stop-opacity="1" />
    			<stop offset="50%" stop-color="#fefefe" stop-opacity="1" />
    			<stop offset="95%" stop-color="#f4aab9" stop-opacity="1" />
    		</linearGradient>
    		<linearGradient id="myGradient3">
    			<stop offset="5%" stop-color="#66ccff" stop-opacity="1" />
    			<stop offset="50%" stop-color="#fefefe" stop-opacity="1" />
    			<stop offset="95%" stop-color="#f4aab9" stop-opacity="1" />
    		</linearGradient>
    	</defs>
    	<polygon points="40,10 10,100 80,40 0,40 70,100" />
    	<polygon points="125,10 95,100 165,40 85,40 155,100" />
    	<polygon points="210,10 180,100 250,40 170,40 240,100" />
    </svg>
    ```

=== "CSS"

    ```css
    polygon {
    	stroke: #333333;
    	stroke-width: 1px;
    }

    polygon:nth-of-type(1) {
    	fill: url("#myGradient1") magenta;
    }

    polygon:nth-of-type(2) {
    	fill: url("#myGradient2") magenta;
    }

    polygon:nth-of-type(3) {
    	fill: url("#myGradient3") magenta;
    }

    #myGradient1 stop {
    	stop-opacity: 1;
    }

    #myGradient2 stop {
    	stop-opacity: 0.8;
    }

    #myGradient3 stop {
    	stop-opacity: 25%;
    }
    ```

Первая звезда полностью непрозрачна. Заливка второй звезды имеет непрозрачность 80%, потому что `stop-opacity: 0.8` перекрыло атрибут `stop-opacity="1"`. Заливка третьей звезды едва заметна при непрозрачности 25%. Обводка во всех случаях остаётся непрозрачной.

## Ссылки

-   Свойство [`stop-opacity`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/stop-opacity) <sup><small>MDN</small></sup>
-   [`stop-color`](stop-color.md)
-   [`opacity`](opacity.md)
