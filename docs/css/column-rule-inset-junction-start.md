---
description: Свойство column-rule-inset-junction-start сдвигает верхние узловые концы сегментов линий колонок.
---

# column-rule-inset-junction-start

Свойство **`column-rule-inset-junction-start`** сдвигает верхние концы сегментов линий колонок, которые являются узловыми: то есть концы в местах пересечения промежутков, где сегменты линий встречаются. Свойство экспериментальное.

## Синтаксис

```css
/* Ключевое слово */
column-rule-inset-junction-start: overlap-join;

/* Значения <length-percentage> */
column-rule-inset-junction-start: 0;
column-rule-inset-junction-start: 1em;
column-rule-inset-junction-start: -5px;
column-rule-inset-junction-start: -25%;

/* Общие значения */
column-rule-inset-junction-start: inherit;
column-rule-inset-junction-start: initial;
column-rule-inset-junction-start: revert;
column-rule-inset-junction-start: revert-layer;
column-rule-inset-junction-start: unset;
```

### Значения

`overlap-join`

: Узловой сегмент продлевается через линию ряда и разрешается в половину `row-gap` плюс половину использованной `row-rule-width`.

`<length-percentage>`

: Размер вставки. Проценты считаются относительно узлового конца, то есть значения `row-gap`.

## Описание

Свойство вставляет или выносит узловые концы у верха сегментов линий колонок. Значение по умолчанию — `0`. Положительные значения уменьшают сегмент, отрицательные значения и ключевое слово `overlap-join` увеличивают его.

Линии колонок рисуются в промежутке колонок одним или несколькими сегментами между соседними колонками grid, соседними flex-элементами или flex-линиями либо соседними колонками многоколоночной раскладки.

Свойство можно задать вместе с [`column-rule-inset-junction-end`](column-rule-inset-junction-end.md) сокращением [`column-rule-inset-junction`](column-rule-inset-junction.md). Все концы сегментов можно задать сокращением `rule-inset`.

## Спецификации

-   [CSS Gap Decorations Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-column-rule-inset-junction-start)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.column-rule-inset-junction-start"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <ul>
    	<li>1</li>
    	<li>2</li>
    	<li>3</li>
    	<li>4</li>
    	<li>5</li>
    	<li>6</li>
    	<li>7</li>
    	<li>8</li>
    	<li>9</li>
    </ul>
    ```

=== "CSS"

    ```css
    ul {
    	display: grid;
    	grid-template-columns: repeat(3, auto);
    	list-style-type: none;
    	gap: 20px;
    	rule: 10px solid olive;
    	column-rule-break: intersection;
    	column-rule-inset-junction-start: 16px;
    }
    ```

Верхние узловые концы сегментов линий колонок вставляются на `16px`.

## Ссылки

-   Свойство [`column-rule-inset-junction-start`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/column-rule-inset-junction-start) <sup><small>MDN</small></sup>
-   [`column-rule-inset-junction-end`](column-rule-inset-junction-end.md)
-   [`column-rule-inset-junction`](column-rule-inset-junction.md)
-   [`column-rule-inset`](column-rule-inset.md)
-   [`column-rule-break`](column-rule-break.md)
