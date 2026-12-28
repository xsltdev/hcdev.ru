---
description: Свойство column-rule-inset-cap-end сдвигает низ концевых концов сегментов линий колонок у конечного края контейнера и в местах без пересечения линий.
---

# column-rule-inset-cap-end

Свойство **`column-rule-inset-cap-end`** сдвигает низ концевых концов сегментов линий колонок у конечного края контейнера, а также концевые концы там, где сегменты линий не пересекаются. Свойство экспериментальное.

## Синтаксис

```css
/* Ключевое слово */
column-rule-inset-cap-end: overlap-join;

/* Значения <length-percentage> */
column-rule-inset-cap-end: 0;
column-rule-inset-cap-end: 1em;
column-rule-inset-cap-end: -5px;
column-rule-inset-cap-end: -25%;

/* Общие значения */
column-rule-inset-cap-end: inherit;
column-rule-inset-cap-end: initial;
column-rule-inset-cap-end: revert;
column-rule-inset-cap-end: revert-layer;
column-rule-inset-cap-end: unset;
```

### Значения

`overlap-join`

: Разрешается в `0`.

`<length-percentage>`

: Размер вставки. Проценты считаются относительно концевого конца: это либо ширина `row-gap`, либо `0`.

## Описание

Свойство вставляет конечный край концевых сегментов. Значение по умолчанию — `0`, что совпадает с `overlap-join`. Положительные значения уменьшают сегмент, отрицательные увеличивают его.

Линии колонок рисуются в промежутке колонок одним или несколькими сегментами между соседними колонками grid, flex-элементами или flex-линиями либо колонками многоколоночной раскладки.

Свойство можно задать вместе с [`column-rule-inset-cap-start`](column-rule-inset-cap-start.md) сокращением [`column-rule-inset-cap`](column-rule-inset-cap.md). Все концы сегментов можно задать сокращением `rule-inset`.

## Спецификации

-   [CSS Gap Decorations Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-column-rule-inset-cap-end)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.column-rule-inset-cap-end"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="flexbox">
    	<div></div>
    	<div></div>
    	<div></div>
    	<div></div>
    	<div></div>
    	<div></div>
    	<div></div>
    </div>
    ```

=== "CSS"

    ```css
    .flexbox {
    	display: flex;
    	flex-wrap: balance;
    	flex-line-count: 3;
    	gap: 20px;
    	rule: 5px solid lightblue;
    	column-rule-color: blue;
    	column-rule-inset-cap-end: 16px;
    }

    .flexbox > div {
    	border: 1px solid green;
    	background-color: lime;
    	flex: 1 1 auto;
    	height: 30px;
    }
    ```

Конечные концевые концы сегментов линий колонок вставляются на `16px`.

## Ссылки

-   Свойство [`column-rule-inset-cap-end`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/column-rule-inset-cap-end) <sup><small>MDN</small></sup>
-   [`column-rule-inset-cap-start`](column-rule-inset-cap-start.md)
-   [`column-rule-inset-cap`](column-rule-inset-cap.md)
-   [`column-rule-inset`](column-rule-inset.md)
