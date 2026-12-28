---
description: Сокращённое свойство column-rule-inset-junction сдвигает верхние и нижние узловые концы сегментов линий колонок.
---

# column-rule-inset-junction

Сокращённое свойство **`column-rule-inset-junction`** сдвигает верхние и нижние концы сегментов линий колонок, которые являются узловыми: то есть концы в местах пересечения промежутков, где сегменты линий встречаются. Свойство экспериментальное.

Свойство `column-rule-inset-junction` является сокращением для [`column-rule-inset-junction-end`](column-rule-inset-junction-end.md) и [`column-rule-inset-junction-start`](column-rule-inset-junction-start.md).

## Синтаксис

```css
/* Ключевое слово */
column-rule-inset-junction: overlap-join;

/* Значения <length-percentage> */
column-rule-inset-junction: 0;
column-rule-inset-junction: 1em;
column-rule-inset-junction: -5px;
column-rule-inset-junction: -25%;

/* Два значения */
column-rule-inset-junction: 0 1em;
column-rule-inset-junction: -5px -25%;
column-rule-inset-junction: overlap-join 10px;

/* Общие значения */
column-rule-inset-junction: inherit;
column-rule-inset-junction: initial;
column-rule-inset-junction: revert;
column-rule-inset-junction: revert-layer;
column-rule-inset-junction: unset;
```

### Значения

`overlap-join`

: Узловой сегмент продлевается через линию ряда и разрешается в половину `row-gap` плюс половину использованной `row-rule-width`.

`<length-percentage>`

: Размер вставки. Проценты считаются относительно узлового конца, то есть значения `row-gap`.

## Описание

Одно значение задаёт оба свойства. Два значения задают `-start` первым и `-end` вторым. Положительные значения уменьшают сегмент, отрицательные значения и ключевое слово `overlap-join` увеличивают его. Значение по умолчанию — `0`.

Вместе с `row-rule-inset-junction` свойство можно задать сокращением `rule-inset-junction`. Вместе с [`column-rule-inset-cap`](column-rule-inset-cap.md) — сокращением [`column-rule-inset`](column-rule-inset.md).

Свойство действует только на линии колонок, разбитые на несколько сегментов. Если линия колонки — один сегмент на всю высоту контейнера, у неё два концевых конца и нет узловых, поэтому изменение `column-rule-inset-junction` её не затрагивает.

## Спецификации

-   [CSS Gap Decorations Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-column-rule-inset-junction)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.column-rule-inset-junction"></bndby-browser-compat>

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
    	<li>10</li>
    	<li>11</li>
    	<li>12</li>
    </ul>
    ```

=== "CSS"

    ```css
    ul {
    	display: grid;
    	grid-template-columns: repeat(6, auto);
    	list-style-type: none;
    	gap: 20px;
    	rule: 10px solid olive;
    	row-rule-color: palegoldenrod;
    	column-rule-break: intersection;
    	column-rule-inset-junction: 16px 0;
    }

    li:nth-of-type(8) {
    	grid-column-end: span 3;
    }
    ```

Начало каждого узлового сегмента линии колонки вставляется на `16px`, конец не вставляется. Без `column-rule-break: intersection` узловых сегментов не было бы.

## Ссылки

-   Свойство [`column-rule-inset-junction`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/column-rule-inset-junction) <sup><small>MDN</small></sup>
-   [`column-rule-inset-junction-start`](column-rule-inset-junction-start.md)
-   [`column-rule-inset-junction-end`](column-rule-inset-junction-end.md)
-   [`column-rule-inset`](column-rule-inset.md)
-   [`column-rule-break`](column-rule-break.md)
