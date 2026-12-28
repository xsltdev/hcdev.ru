---
description: Свойство lighting-color задаёт цвет источника света для фильтров feDiffuseLighting и feSpecularLighting.
---

# lighting-color

Свойство **`lighting-color`** задаёт цвет источника света для примитивов освещения `<feDiffuseLighting>` и `<feSpecularLighting>` внутри SVG-элемента `<filter>`. Если свойство задано, оно перекрывает атрибут `lighting-color`.

!!!note "Примечание"

	Свойство `lighting-color` применяется только к элементам `<feDiffuseLighting>` и `<feSpecularLighting>`, вложенным в `<svg>`.

## Синтаксис

```css
/* Значения <color> */
lighting-color: red;
lighting-color: hsl(120deg 75% 25% / 60%);
lighting-color: currentColor;

/* Общие значения */
lighting-color: inherit;
lighting-color: initial;
lighting-color: revert;
lighting-color: revert-layer;
lighting-color: unset;
```

### Значения

`<color>`

: Цвет освещения. Можно использовать любое допустимое CSS-значение `<color>`.

## Спецификации

-   [Filter Effects Module Level 1](https://drafts.csswg.org/filter-effects/#LightingColorProperty)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.lighting-color"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg viewBox="0 0 420 120" xmlns="http://www.w3.org/2000/svg">
    	<filter id="flood1">
    		<feDiffuseLighting lighting-color="red">
    			<fePointLight x="75" y="30" z="10" />
    		</feDiffuseLighting>
    	</filter>
    	<filter id="flood2">
    		<feSpecularLighting specularExponent="5" lighting-color="red">
    			<fePointLight x="225" y="75" z="5" />
    		</feSpecularLighting>
    	</filter>

    	<rect id="r1" filter="url(#flood1)" />
    	<rect id="r2" filter="url(#flood2)" />
    </svg>
    ```

=== "CSS"

    ```css
    svg {
    	background-image: repeating-linear-gradient(
    		45deg,
    		transparent 0 9px,
    		#cccccc 0px 10px
    	);
    }

    rect {
    	width: 100px;
    	height: 100px;
    	x: 10px;
    	y: 10px;
    }

    #r2 {
    	x: 150px;
    }

    feDiffuseLighting {
    	lighting-color: blue;
    }

    feSpecularLighting {
    	lighting-color: #f09;
    }
    ```

Атрибуты задавали цвет обоих фильтров как `red`, но CSS-свойство `lighting-color` перекрыло эти значения.

## Ссылки

-   Свойство [`lighting-color`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/lighting-color) <sup><small>MDN</small></sup>
-   [`flood-color`](flood-color.md)
-   [`flood-opacity`](flood-opacity.md)
-   [`fill`](fill.md)
-   [`color`](color.md)
-   [`filter`](filter.md)
