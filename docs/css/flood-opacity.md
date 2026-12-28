---
description: Свойство flood-opacity задаёт непрозрачность заливки подобласти фильтра в элементах feFlood и feDropShadow.
---

# flood-opacity

Свойство **`flood-opacity`** задаёт непрозрачность текущей подобласти примитива фильтра в элементах `<feFlood>` и `<feDropShadow>` внутри `<filter>`. Если свойство задано, оно перекрывает атрибут `flood-opacity`.

Значение влияет на альфа-канал [`flood-color`](flood-color.md): оно может сделать цвет более прозрачным, но не может сделать его более непрозрачным, чем задано в `flood-color`.

!!!note "Примечание"

	Свойство `flood-opacity` применяется только к элементам `<feFlood>` и `<feDropShadow>`, вложенным в `<svg>`.

## Синтаксис

```css
/* Числовые и процентные значения */
flood-opacity: 0.2;
flood-opacity: 20%;

/* Общие значения */
flood-opacity: inherit;
flood-opacity: initial;
flood-opacity: revert;
flood-opacity: revert-layer;
flood-opacity: unset;
```

### Значения

`number`

: Число от `0` до `1` включительно.

`percentage`

: Процент от `0%` до `100%` включительно.

При `0` или `0%` заливка полностью прозрачна. При `1` или `100%` используется полная непрозрачность значения `flood-color`, которое само может быть частично прозрачным.

## Спецификации

-   [Filter Effects Module Level 1](https://drafts.csswg.org/filter-effects/#FloodOpacityProperty)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.flood-opacity"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg viewBox="0 0 420 120" xmlns="http://www.w3.org/2000/svg">
    	<filter id="flood1">
    		<feFlood flood-color="seagreen" flood-opacity="1" />
    	</filter>
    	<filter id="flood2">
    		<feFlood flood-color="seagreen" flood-opacity="0" />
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

    #flood1 feFlood {
    	flood-opacity: 0.5;
    }
    #flood2 feFlood {
    	flood-opacity: 90%;
    }
    ```

Атрибуты задавали первый квадрат полностью непрозрачным, а второй — полностью прозрачным. CSS перекрыл эти значения: фильтры стали непрозрачными на 50% и 90%.

## Ссылки

-   Свойство [`flood-opacity`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/flood-opacity) <sup><small>MDN</small></sup>
-   [`flood-color`](flood-color.md)
-   [`fill`](fill.md)
-   [`opacity`](opacity.md)
-   [`box-shadow`](box-shadow.md)
