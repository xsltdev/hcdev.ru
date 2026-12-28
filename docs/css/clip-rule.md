---
description: Свойство clip-rule определяет, какие пиксели внутри блока маски считаются лежащими внутри фигуры обрезки, когда части пути перекрываются.
---

# clip-rule

Свойство **`clip-rule`** определяет, какие пиксели внутри блока маски лежат внутри фигуры обрезки, заданной clip path, а какие — снаружи, когда части пути перекрывают друг друга.

Свойство применяется только к SVG-элементам внутри `<clipPath>` и перекрывает значение атрибута `clip-rule`, если он задан. По сути `clip-rule` работает как `fill-rule`, но для определений `<clipPath>`. На CSS-фигуры `basic-shape` оно не действует.

## Синтаксис

```css
/* Ключевые слова */
clip-rule: nonzero;
clip-rule: evenodd;

/* Общие значения */
clip-rule: inherit;
clip-rule: initial;
clip-rule: revert;
clip-rule: revert-layer;
clip-rule: unset;
```

### Значения

`nonzero`

: Для каждой точки в блоке маски проводится луч в произвольном направлении. Каждый раз, когда луч пересекает часть пути обрезки, счётчик увеличивается на единицу, если эта часть движется слева направо относительно луча, и уменьшается на единицу, если часть движется справа налево. Если итог равен нулю, точка лежит снаружи фигуры, иначе — внутри.

`evenodd`

: Для каждой точки в блоке маски проводится луч в произвольном направлении. Каждое пересечение с путём увеличивает счётчик на единицу. Если итог чётный, точка лежит снаружи, иначе — внутри. Ноль считается чётным.

## Спецификации

-   [CSS Masking Module Level 1](https://drafts.csswg.org/css-masking/#the-clip-rule)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.clip-rule"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg>
    	<clipPath id="star1">
    		<path d="M50,0 21,90 98,35 2,35 79,90z" />
    	</clipPath>
    	<rect clip-path="url(#star1)" width="95" height="95" />
    </svg>

    <svg>
    	<clipPath id="star2">
    		<path d="M50,0 21,90 98,35 2,35 79,90z" />
    	</clipPath>
    	<rect clip-path="url(#star2)" width="95" height="95" />
    </svg>

    <svg id="star3">
    	<path d="M50,0 21,90 98,35 2,35 79,90z" />
    </svg>
    ```

=== "CSS"

    ```css
    body {
    	display: flex;
    	gap: 20px;
    }
    svg {
    	width: 110px;
    	height: 110px;
    }

    #star1 path {
    	clip-rule: evenodd;
    }

    #star2 path {
    	clip-rule: nonzero;
    }

    #star3 path {
    	fill: none;
    	stroke: black;
    	stroke-width: 1;
    }
    ```

Звезда построена пересекающимися линиями. При `evenodd` центр остаётся пустым, при `nonzero` заливается. Третий SVG показывает сами линии пути.

## Ссылки

-   Свойство [`clip-rule`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/clip-rule) <sup><small>MDN</small></sup>
-   [`clip-path`](clip-path.md)
