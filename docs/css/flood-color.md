---
description: Свойство flood-color задаёт цвет заливки подобласти фильтра в элементах feFlood и feDropShadow.
---

# flood-color

Свойство **`flood-color`** задаёт цвет текущей подобласти примитива фильтра в элементах `<feFlood>` и `<feDropShadow>` внутри `<filter>`. Если свойство задано, оно перекрывает атрибут `flood-color` элемента.

!!!note "Примечание"

	Свойство `flood-color` применяется только к элементам `<feFlood>` и `<feDropShadow>`, вложенным в `<svg>`.

## Синтаксис

```css
/* Значения <color> */
flood-color: red;
flood-color: hsl(120deg 75% 25% / 60%);
flood-color: currentColor;

/* Общие значения */
flood-color: inherit;
flood-color: initial;
flood-color: revert;
flood-color: revert-layer;
flood-color: unset;
```

### Значения

`<color>`

: Цвет заливки фильтра. Можно использовать любое допустимое CSS-значение `<color>`.

## Спецификации

-   [Filter Effects Module Level 1](https://drafts.csswg.org/filter-effects/#FloodColorProperty)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.flood-color"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg viewBox="0 0 420 120" xmlns="http://www.w3.org/2000/svg">
    	<filter id="flood1">
    		<feFlood flood-color="seagreen" />
    	</filter>
    	<filter id="flood2">
    		<feFlood flood-color="seagreen" />
    	</filter>

    	<rect id="r1" filter="url(#flood1)" />
    	<rect id="r2" filter="url(#flood2)" />
    </svg>
    ```

=== "CSS"

    ```css
    rect {
    	width: 100px;
    	height: 100px;
    	x: 10px;
    	y: 10px;
    }
    #r2 {
    	x: 150px;
    }

    #flood1 feFlood {
    	flood-color: rebeccapurple;
    }
    #flood2 feFlood {
    	flood-color: #f36;
    }
    ```

Атрибуты задавали квадратам цвет `seagreen`, но CSS-свойство `flood-color` перекрыло эти значения.

## Ссылки

-   Свойство [`flood-color`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/flood-color) <sup><small>MDN</small></sup>
-   [`flood-opacity`](flood-opacity.md)
-   [`lighting-color`](lighting-color.md)
-   [`fill`](fill.md)
-   [`color`](color.md)
-   [`box-shadow`](box-shadow.md)
