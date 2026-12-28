---
description: Экспериментальное сокращённое свойство row-rule-inset смещает концы сегментов линий строк у краёв контейнера и в местах пересечения.
---

# row-rule-inset

Экспериментальное сокращённое свойство **`row-rule-inset`** позволяет сместить все концы сегментов линий строк у краёв и в местах пересечения на одинаковые или разные значения.

Свойство является сокращением для:

-   [`row-rule-inset-cap-end`](row-rule-inset-cap-end.md)
-   [`row-rule-inset-cap-start`](row-rule-inset-cap-start.md)
-   [`row-rule-inset-junction-end`](row-rule-inset-junction-end.md)
-   [`row-rule-inset-junction-start`](row-rule-inset-junction-start.md)

## Синтаксис

```css
/* Одно значение */
row-rule-inset: overlap-join;
row-rule-inset: 0;
row-rule-inset: 1em;
row-rule-inset: -5px;
row-rule-inset: -25%;

/* Значения начала и конца */
row-rule-inset: overlap-join 1em;
row-rule-inset: -5px -25%;

/* Значения краёв и пересечений */
row-rule-inset: 0 / 1em;
row-rule-inset: -5px / -25%;

/* cap-start cap-end / junction-start junction-end */
row-rule-inset: 0 1em / -5px -25%;
row-rule-inset: -1em 1em / overlap-join 5%;

/* Общие значения */
row-rule-inset: inherit;
row-rule-inset: initial;
row-rule-inset: revert;
row-rule-inset: revert-layer;
row-rule-inset: unset;
```

### Значения

`overlap-join`

: Сегмент пересечения продолжается через линию столбца и вычисляется как половина `column-gap` плюс половина используемой `column-rule-width`. Для концов у краёв контейнера вычисляется как `0`.

`<length-percentage>`

: Размер смещения. Проценты считаются от ширины пересекаемого зазора: для концов в местах пересечения это ширина `column-gap`, для концов у края контейнера — `0`.

## Описание

Сокращение задаёт `row-rule-inset-cap-start`, `row-rule-inset-cap-end`, `row-rule-inset-junction-start` и `row-rule-inset-junction-end` одной декларацией. Положительные значения уменьшают сегмент, отрицательные увеличивают его. Значение по умолчанию — `0`.

Если указано одно значение, все четыре свойства получают это значение.

Если указаны два значения, `row-rule-inset-cap-start` и `row-rule-inset-junction-start` получают первое значение, а `row-rule-inset-cap-end` и `row-rule-inset-junction-end` — второе.

Если между двумя значениями есть косая черта, `row-rule-inset-cap-start` и `row-rule-inset-cap-end` получают первое значение, а `row-rule-inset-junction-start` и `row-rule-inset-junction-end` — второе:

```css
row-rule-inset: cap / junction;
```

При четырёх значениях косая черта ставится между значениями краёв и пересечений:

```css
row-rule-inset: cap-start cap-end / junction-start junction-end;
```

Свойства `row-rule-inset` и `column-rule-inset` можно задать сокращением `rule-inset`.

### Процентные значения

От чего считаются проценты, зависит от положения конца. Для внутренних концов проценты считаются от ширины зазора, которого касается конец, обычно от `column-gap`, плюс дополнительное пространство из-за `align-content`. Для концов у края контейнера проценты считаются от `0`. Например, `row-rule-inset: 50%` даёт половину зазора столбца во внутренних пересечениях и `0` у краёв контейнера.

## Спецификации

-   [CSS Gaps Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-row-rule-inset)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.row-rule-inset"></bndby-browser-compat>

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
    	row-rule: 10px solid olive;
    	column-rule: 10px solid palegoldenrod;
    	rule-overlap: row-over-column;
    	rule-break: intersection;
    	border: 1px solid;
    	row-rule-inset: 16px / 32px;
    }
    ```

При наличии косой черты первое значение задаёт концы у края контейнера, а второе — концы в местах пересечения. Без косой черты первое значение задаёт начала линий строк, а второе — концы.

## Ссылки

-   Свойство [`row-rule-inset`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/row-rule-inset) <sup><small>MDN</small></sup>
-   [`row-rule-break`](row-rule-break.md)
-   [`rule-break`](rule-break.md)
-   [`rule-overlap`](rule-overlap.md)
-   [`rule-visibility-items`](rule-visibility-items.md)
-   [`rule`](rule.md)
