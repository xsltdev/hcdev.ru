---
description: Свойство cy задаёт координату центра SVG-элементов circle и ellipse по оси Y.
---

# cy

Свойство **`cy`** задаёт координату центра SVG-элементов `<circle>` и `<ellipse>` по оси Y. Если свойство задано, оно перекрывает атрибут `cy` элемента.

!!!note "Примечание"

	Хотя SVG-элемент `<radialGradient>` поддерживает атрибут `cy`, CSS-свойство `cy` применяется только к `<circle>` и `<ellipse>`, вложенным в `<svg>`. На `<radialGradient>`, другие SVG-элементы, HTML-элементы и псевдоэлементы оно не действует.

## Синтаксис

```css
/* Длина и процент */
cy: 3px;
cy: 20%;

/* Общие значения */
cy: inherit;
cy: initial;
cy: revert;
cy: revert-layer;
cy: unset;
```

### Значения

`<length>`

: Абсолютная или относительная длина в любой единице типа `<length>`. Отрицательные значения недопустимы.

`<percentage>`

: Процент считается относительно высоты текущего SVG-viewport.

## Спецификации

-   [Scalable Vector Graphics (SVG) 2](https://w3c.github.io/svgwg/svg2-draft/geometry.html#CY)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.cy"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg xmlns="http://www.w3.org/2000/svg">
    	<circle cx="50" cy="50" r="30" />
    	<circle cx="50" cy="50" r="30" />
    	<ellipse cx="150" cy="50" rx="20" ry="40" />
    	<ellipse cx="150" cy="50" rx="20" ry="40" />
    </svg>
    ```

=== "CSS"

    ```css
    svg {
    	border: 1px solid;
    }

    circle:first-of-type {
    	cy: 30px;
    	fill: lightgreen;
    	stroke: black;
    }
    ellipse:first-of-type {
    	cy: 100px;
    	fill: pink;
    	stroke: black;
    }
    ```

Центр оформленного круга находится в `30px` от верхнего края SVG-viewport, центр оформленного эллипса — в `100px`. Неоформленные фигуры сохраняют координату `50` из атрибутов.

## Ссылки

-   Свойство [`cy`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/cy) <sup><small>MDN</small></sup>
-   [`cx`](cx.md)
