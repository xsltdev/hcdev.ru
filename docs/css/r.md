---
description: Свойство r задаёт радиус окружности и применяется только к SVG-элементу circle.
---

# r

Свойство **`r`** задаёт радиус окружности. Его можно использовать только с SVG-элементом `<circle>`. Если свойство задано, оно перекрывает атрибут `r` окружности.

!!!note "Примечание"

	Свойство `r` применяется только к элементам `<circle>`, вложенным в `<svg>`. На другие SVG-элементы, HTML-элементы и псевдоэлементы оно не действует.

## Синтаксис

```css
/* Длина и проценты */
r: 3px;
r: 20%;

/* Общие значения */
r: inherit;
r: initial;
r: revert;
r: revert-layer;
r: unset;
```

### Значения

Длина и процент задают радиус окружности.

`<длина>`

: Абсолютные и относительные длины можно записывать в любых единицах типа `<length>`. Отрицательные значения недопустимы.

`<процент>`

: Проценты считаются от нормализованной диагонали текущего SVG-вьюпорта: `sqrt(width² + height²) / sqrt(2)`.

## Спецификации

-   [Scalable Vector Graphics (SVG) 2](https://w3c.github.io/svgwg/svg2-draft/geometry.html#R)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.r"></bndby-browser-compat>

## Пример

В примере две одинаковые окружности с радиусом `10` и одним центром. CSS стилизует только первую окружность и перекрывает атрибут `r`. Размер SVG по умолчанию — `300px` в ширину и `150px` в высоту.

=== "HTML"

    ```html
    <svg xmlns="http://www.w3.org/2000/svg">
    	<circle cx="50" cy="50" r="10" />
    	<circle cx="50" cy="50" r="10" />
    </svg>
    ```

=== "CSS"

    ```css
    svg {
    	border: 1px solid black;
    }

    circle:first-of-type {
    	r: 30px;
    	fill: lightgreen;
    	stroke: black;
    }
    ```

## Ссылки

-   Свойство [`r`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/r) <sup><small>MDN</small></sup>
-   [`rx`](rx.md)
-   [`ry`](ry.md)
-   [`border-radius`](border-radius.md)
-   [`radial-gradient`](radial-gradient.md)
