---
description: Сокращённое свойство column-rule-inset-cap сдвигает концевые концы сегментов линий колонок у краёв контейнера и в местах без пересечения с другими линиями.
---

# column-rule-inset-cap

Сокращённое свойство **`column-rule-inset-cap`** сдвигает концевые концы сегментов линий колонок у начального и конечного краёв контейнера, а также концы, где сегменты не пересекаются с другими линиями рядов или колонок. Свойство экспериментальное.

Свойство `column-rule-inset-cap` является сокращением для [`column-rule-inset-cap-end`](column-rule-inset-cap-end.md) и [`column-rule-inset-cap-start`](column-rule-inset-cap-start.md).

## Синтаксис

```css
/* Ключевое слово */
column-rule-inset-cap: overlap-join;

/* Значения <length-percentage> */
column-rule-inset-cap: 0;
column-rule-inset-cap: 1em;
column-rule-inset-cap: -5px;
column-rule-inset-cap: -25%;

/* Два значения */
column-rule-inset-cap: overlap-join 1em;
column-rule-inset-cap: -5px -25%;

/* Общие значения */
column-rule-inset-cap: inherit;
column-rule-inset-cap: initial;
column-rule-inset-cap: revert;
column-rule-inset-cap: revert-layer;
column-rule-inset-cap: unset;
```

### Значения

`overlap-join`

: Разрешается в `0`.

`<length-percentage>`

: Размер вставки. Проценты считаются относительно ширины пересекающего промежутка: для концов у узлов это ширина `row-gap`, для концов у края контейнера — `0`.

## Описание

Одно значение задаёт оба свойства. Два значения задают `-start` первым и `-end` вторым. Значение по умолчанию — `0`, что для концевых концов совпадает с `overlap-join`. Положительные значения уменьшают сегмент, отрицательные увеличивают его.

Линии колонок рисуются в промежутке колонок одним или несколькими сегментами между соседними колонками grid, flex-элементами или flex-линиями либо колонками многоколоночной раскладки. Разбивку на сегменты задаёт [`column-rule-break`](column-rule-break.md).

Длины вставляют сегменты на указанную величину; отрицательные длины выносят концевые сегменты за верхний и нижний края контейнера. Проценты у края контейнера считаются относительно `0` и поэтому не действуют. Для внутренних сегментов процент считается относительно `row-gap`: `-50%` продлевает сегмент до середины промежутка, `-100%` — через весь промежуток.

Вместе с [`column-rule-inset-junction`](column-rule-inset-junction.md) свойство можно задать сокращением [`column-rule-inset`](column-rule-inset.md). Вместе с `row-rule-inset-cap` — сокращением `rule-inset-cap`.

## Спецификации

-   [CSS Gap Decorations Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-column-rule-inset-cap)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.column-rule-inset-cap"></bndby-browser-compat>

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
    	column-rule-inset-cap: 16px;
    }

    .flexbox > div {
    	border: 1px solid green;
    	background-color: lime;
    	flex: 1 1 auto;
    	height: 30px;
    }
    ```

Концевые концы сегментов линий колонок вставляются на `16px` с обеих сторон.

## Ссылки

-   Свойство [`column-rule-inset-cap`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/column-rule-inset-cap) <sup><small>MDN</small></sup>
-   [`column-rule-inset-cap-start`](column-rule-inset-cap-start.md)
-   [`column-rule-inset-cap-end`](column-rule-inset-cap-end.md)
-   [`column-rule-inset`](column-rule-inset.md)
