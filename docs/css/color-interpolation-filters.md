---
description: Свойство color-interpolation-filters задаёт цветовое пространство для операций SVG-фильтров.
---

# color-interpolation-filters

Свойство **`color-interpolation-filters`** задаёт цветовое пространство для операций изображения, выполняемых SVG-фильтрами. Если свойство объявлено явно, оно перекрывает значение одноимённого атрибута элемента.

!!!note "Примечание"

	Свойство относится только к операциям SVG-фильтров. Оно не действует на примитивы вроде `<feOffset>`, `<feImage>`, `<feTile>` и `<feFlood>`, а применяется к элементам эффектов фильтра, например `<feBlend>`.

!!!note "Примечание"

	У SVG-атрибута `color-interpolation` начальное значение `sRGB`, а у `color-interpolation-filters` — `linearRGB`. Поэтому по умолчанию интерполяция в фильтрах происходит в другом пространстве, чем остальные цветовые интерполяции.

## Синтаксис

```css
color-interpolation-filters: auto;
color-interpolation-filters: linearRGB;
color-interpolation-filters: sRGB;

/* Общие значения */
color-interpolation-filters: inherit;
color-interpolation-filters: initial;
color-interpolation-filters: revert;
color-interpolation-filters: revert-layer;
color-interpolation-filters: unset;
```

### Значения

`linearRGB`

: Интерполяция выполняется в линеаризованном RGB-пространстве, описанном в спецификации sRGB. Это значение по умолчанию.

`sRGB`

: Интерполяция выполняется в гамма-кодированном пространстве sRGB.

`auto`

: Браузер может выбрать пространство `sRGB` или `linearRGB`. Автор не требует конкретного пространства интерполяции.

## Спецификации

-   [Filter Effects Module Level 1](https://drafts.csswg.org/filter-effects/#ColorInterpolationFiltersProperty)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.color-interpolation-filters"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg width="220" height="120">
    	<filter id="blend-linear">
    		<feBlend in="SourceGraphic" in2="BackgroundImage" mode="multiply" />
    	</filter>
    	<filter id="blend-srgb">
    		<feBlend in="SourceGraphic" in2="BackgroundImage" mode="multiply" />
    	</filter>
    	<rect width="100" height="100" fill="crimson" filter="url(#blend-linear)" />
    	<rect
    		x="110"
    		width="100"
    		height="100"
    		fill="crimson"
    		filter="url(#blend-srgb)" />
    </svg>
    ```

=== "CSS"

    ```css
    #blend-linear {
    	color-interpolation-filters: linearRGB;
    }

    #blend-srgb {
    	color-interpolation-filters: sRGB;
    }
    ```

Первый фильтр смешивает цвета в `linearRGB`, второй — в `sRGB`.

## Ссылки

-   Свойство [`color-interpolation-filters`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/color-interpolation-filters) <sup><small>MDN</small></sup>
-   [`color-interpolation`](color-interpolation.md)
