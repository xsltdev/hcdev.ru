---
description: Сокращённое свойство column-rule-inset сдвигает концы сегментов линий колонок у краёв контейнера и в местах пересечения.
---

# column-rule-inset

Сокращённое свойство **`column-rule-inset`** сдвигает все концевые и узловые концы сегментов линий колонок на одинаковые или разные значения. Свойство экспериментальное.

Свойство `column-rule-inset` является сокращением для [`column-rule-inset-cap-end`](column-rule-inset-cap-end.md), [`column-rule-inset-cap-start`](column-rule-inset-cap-start.md), [`column-rule-inset-junction-end`](column-rule-inset-junction-end.md) и [`column-rule-inset-junction-start`](column-rule-inset-junction-start.md).

## Синтаксис

```css
/* Одно значение */
column-rule-inset: overlap-join;
column-rule-inset: 0;
column-rule-inset: 1em;
column-rule-inset: -5px;
column-rule-inset: -25%;

/* Начало и конец */
column-rule-inset: overlap-join 1em;
column-rule-inset: -5px -25%;

/* Края и узлы */
column-rule-inset: 0 / 1em;
column-rule-inset: -5px / -25%;

/* cap-start cap-end / junction-start junction-end */
column-rule-inset: 0 1em / -5px -25%;
column-rule-inset: -1em 1em / overlap-join 5%;

/* Общие значения */
column-rule-inset: inherit;
column-rule-inset: initial;
column-rule-inset: revert;
column-rule-inset: revert-layer;
column-rule-inset: unset;
```

### Значения

`overlap-join`

: Узловой сегмент продлевается через линию ряда и разрешается в половину `row-gap` плюс половину использованной `row-rule-width`. Для концевых концов разрешается в `0`.

`<length-percentage>`

: Размер вставки. Проценты считаются относительно ширины пересекающего промежутка: для концов у узлов это ширина `row-gap`, для концов у края контейнера — `0`.

## Описание

Положительные значения уменьшают (вставляют) сегмент, отрицательные увеличивают (выносят) его. Значение по умолчанию — `0`.

-   Одно значение задаёт все четыре свойства.
-   Два значения задают начало (`cap-start` и `junction-start`) первым значением, конец (`cap-end` и `junction-end`) — вторым.
-   Если между двумя значениями стоит косая черта, первое задаёт оба концевых свойства, второе — оба узловых.
-   Четыре значения записываются как `cap-start cap-end / junction-start junction-end`.

Процент у внутренних концов считается относительно ширины промежутка, которого касается конец, обычно `row-gap` плюс дополнительное место из-за `align-content`. Процент у края контейнера считается относительно `0`. Например, `column-rule-inset: 50%` даёт половину промежутка ряда во внутренних узлах и `0` у краёв контейнера.

Вместе с `row-rule-inset` свойство можно задать сокращением `rule-inset`.

## Спецификации

-   [CSS Gap Decorations Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-column-rule-inset)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.column-rule-inset"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <article>
    	<section>
    		<h2>flex-direction: row</h2>
    		<div class="flexbox">
    			<div></div>
    			<div></div>
    			<div></div>
    			<div></div>
    			<div></div>
    			<div></div>
    			<div></div>
    		</div>
    	</section>
    	<section>
    		<h2>flex-direction: column</h2>
    		<div class="flexbox column">
    			<div></div>
    			<div></div>
    			<div></div>
    			<div></div>
    			<div></div>
    			<div></div>
    			<div></div>
    		</div>
    	</section>
    </article>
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
    	column-rule-inset: 12px;
    }

    .column {
    	flex-direction: column;
    }

    .flexbox > div {
    	border: 1px solid green;
    	background-color: lime;
    	flex: 1 1 auto;
    	height: 30px;
    }
    ```

Все концы сегментов линий колонок вставляются на `12px`.

## Ссылки

-   Свойство [`column-rule-inset`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/column-rule-inset) <sup><small>MDN</small></sup>
-   [`column-rule-inset-cap`](column-rule-inset-cap.md)
-   [`column-rule-inset-junction`](column-rule-inset-junction.md)
-   [`column-rule-break`](column-rule-break.md)
-   [`column-rule`](column-rule.md)
