---
description: Свойство cx задаёт координату центра SVG-элементов circle и ellipse по оси X.
---

# cx

Свойство **`cx`** задаёт координату центра SVG-элементов `<circle>` и `<ellipse>` по оси X. Если свойство задано, оно перекрывает атрибут `cx` элемента.

!!!note "Примечание"

	Хотя SVG-атрибут `cx` относится и к элементу `<radialGradient>`, CSS-свойство `cx` применяется только к `<circle>` и `<ellipse>`, вложенным в `<svg>`. На `<radialGradient>`, другие SVG-элементы, HTML-элементы и псевдоэлементы оно не действует.

## Синтаксис

```css
/* Длина и процент */
cx: 20px;
cx: 20%;

/* Общие значения */
cx: inherit;
cx: initial;
cx: revert;
cx: revert-layer;
cx: unset;
```

### Значения

`<length>`

: Абсолютная или относительная длина в любой единице типа `<length>`. Отрицательные значения недопустимы.

`<percentage>`

: Процент считается относительно ширины текущего SVG-viewport.

## Спецификации

-   [Scalable Vector Graphics (SVG) 2](https://w3c.github.io/svgwg/svg2-draft/geometry.html#CX)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.cx"></bndby-browser-compat>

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
    	cx: 30px;
    	fill: lightgreen;
    	stroke: black;
    }
    ellipse:first-of-type {
    	cx: 180px;
    	fill: pink;
    	stroke: black;
    }
    ```

Центр оформленного круга находится в `30px` от левого края SVG-viewport, центр оформленного эллипса — в `180px`. Неоформленные фигуры сохраняют координаты из атрибутов: `50` и `150`.

## Ссылки

-   Свойство [`cx`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/cx) <sup><small>MDN</small></sup>
-   [`cy`](cy.md)
