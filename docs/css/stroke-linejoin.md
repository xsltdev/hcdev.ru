---
description: Свойство stroke-linejoin задаёт форму углов обводки путей SVG-элемента.
---

# stroke-linejoin

Свойство **`stroke-linejoin`** задаёт форму, которая используется в углах обведённых путей SVG-элемента. Если свойство задано, оно перекрывает атрибут `stroke-linejoin` элемента.

Свойство применяется к SVG-фигурам, образующим углы, и к текстовым элементам. Поскольку оно наследуется, его можно задать, например, на `<g>`.

## Синтаксис

```css
/* Ключевые слова */
stroke-linejoin: bevel;
stroke-linejoin: miter;
stroke-linejoin: round;

/* Общие значения */
stroke-linejoin: inherit;
stroke-linejoin: initial;
stroke-linejoin: revert;
stroke-linejoin: revert-layer;
stroke-linejoin: unset;
```

### Значения

`bevel`

: Сегменты пути соединяются скошенным углом. Скос образуется обрезкой угла линией, перпендикулярной биссектрисе угла между подотрезками в точке соединения.

`miter`

: Сегменты пути соединяются острым углом. Угол образуется продлением внешних краёв обводки по касательным сегментов до их пересечения. Это значение по умолчанию.

`round`

: Сегменты пути соединяются скруглённым углом. Соединение обрезается как при `bevel`, затем к нему добавляется залитая дуга, касательная к краям.

Следующие значения определены, но не поддерживаются ни одним браузером:

`arcs`

: Угол образуется дугами с той же кривизной, что и внешние края обводки в точке соединения.

`crop`

: Угол продолжается за точку соединения на минимальное расстояние, нужное для выпуклого угла. По действию это эквивалентно `miter` со значением [`stroke-miterlimit`](stroke-miterlimit.md) `1`.

`fallback`

: Ведёт себя как `crop bevel`, когда превышен предел `stroke-miterlimit`. Значение помечено как находящееся под угрозой исключения из спецификации.

## Спецификации

-   [CSS Fill and Stroke Module Level 3](https://drafts.csswg.org/fill-stroke-3/#stroke-linejoin)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.stroke-linejoin"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg viewBox="0 0 15 12" xmlns="http://www.w3.org/2000/svg">
    	<g stroke="black" stroke-width="1" fill="none">
    		<path d="M2,5  a2,2 0,0,0 2,-3 a3,3 0 0 1 2,3.5" />
    		<path d="M8,5  a2,2 0,0,0 2,-3 a3,3 0 0 1 2,3.5" />
    		<path d="M2,11 a2,2 0,0,0 2,-3 a3,3 0 0 1 2,3.5" />
    		<path d="M8,11 a2,2 0,0,0 2,-3 a3,3 0 0 1 2,3.5" />
    	</g>
    </svg>
    ```

=== "CSS"

    ```css
    path:nth-child(1) {
    	stroke-linejoin: bevel;
    }
    path:nth-child(2) {
    	stroke-linejoin: round;
    }
    path:nth-child(3) {
    	stroke-linejoin: miter;
    }
    path:nth-child(4) {
    	stroke-linejoin: miter;
    	stroke-miterlimit: 2;
    }
    ```

Первый путь скошен, второй скруглён, третий имеет острый угол. У четвёртого тоже `miter`, но `stroke-miterlimit: 2` заставляет угол стать скошенным.

## Ссылки

-   Свойство [`stroke-linejoin`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/stroke-linejoin) <sup><small>MDN</small></sup>
-   [`stroke-dasharray`](stroke-dasharray.md)
-   [`stroke-dashoffset`](stroke-dashoffset.md)
-   [`stroke-linecap`](stroke-linecap.md)
-   [`stroke-miterlimit`](stroke-miterlimit.md)
-   [`stroke-opacity`](stroke-opacity.md)
-   [`stroke-width`](stroke-width.md)
-   [`stroke`](stroke.md)
