---
description: Свойство column-rule-inset-cap-start сдвигает верх концевых концов сегментов линий колонок у начального края контейнера и в местах без пересечения линий.
---

# column-rule-inset-cap-start

Свойство **`column-rule-inset-cap-start`** сдвигает верх концевых концов сегментов линий колонок у начального края контейнера, а также концевые концы там, где сегменты линий не пересекаются. Свойство экспериментальное.

## Синтаксис

```css
/* Ключевое слово */
column-rule-inset-cap-start: overlap-join;

/* Значения <length-percentage> */
column-rule-inset-cap-start: 0;
column-rule-inset-cap-start: 1em;
column-rule-inset-cap-start: -5px;
column-rule-inset-cap-start: -25%;

/* Общие значения */
column-rule-inset-cap-start: inherit;
column-rule-inset-cap-start: initial;
column-rule-inset-cap-start: revert;
column-rule-inset-cap-start: revert-layer;
column-rule-inset-cap-start: unset;
```

### Значения

`overlap-join`

: Разрешается в `0`.

`<length-percentage>`

: Размер вставки. Проценты считаются относительно концевого конца: это либо ширина `row-gap`, либо `0`.

## Описание

Свойство вставляет начальный край концевых сегментов. Значение по умолчанию — `0`, что совпадает с `overlap-join`. Положительные значения уменьшают сегмент, отрицательные увеличивают его.

Концевой конец сегмента — любой конец, который не является узловым. Сюда входят концы у краёв содержимого контейнера и концы у пересечения промежутков, где других сегментов линий нет.

Длины вставляют и внутренние, и краевые концевые сегменты. Отрицательные длины выносят краевые сегменты за начальный край контейнера. Проценты внутренних сегментов считаются относительно `row-gap`. Для концевых сегментов у начального края контейнера процент считается относительно `0`, поэтому такие сегменты никогда не выходят выше контейнера из-за процентного значения.

Свойство можно задать вместе с [`column-rule-inset-cap-end`](column-rule-inset-cap-end.md) сокращением [`column-rule-inset-cap`](column-rule-inset-cap.md). Все концы сегментов можно задать сокращением `rule-inset`.

Концевые концы не зависят от [`column-rule-break`](column-rule-break.md), которое управляет только узловыми разрывами. На них влияет [`column-rule-visibility-items`](column-rule-visibility-items.md).

## Спецификации

-   [CSS Gap Decorations Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-column-rule-inset-cap-start)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.column-rule-inset-cap-start"></bndby-browser-compat>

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
    	column-rule-inset-cap-start: 16px;
    }

    .flexbox > div {
    	border: 1px solid green;
    	background-color: lime;
    	flex: 1 1 auto;
    	height: 30px;
    }
    ```

Начальные концевые концы сегментов линий колонок вставляются на `16px`.

## Ссылки

-   Свойство [`column-rule-inset-cap-start`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/column-rule-inset-cap-start) <sup><small>MDN</small></sup>
-   [`column-rule-inset-cap-end`](column-rule-inset-cap-end.md)
-   [`column-rule-inset-cap`](column-rule-inset-cap.md)
-   [`column-rule-inset`](column-rule-inset.md)
