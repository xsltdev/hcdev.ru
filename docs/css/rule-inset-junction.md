---
description: Экспериментальное сокращённое свойство rule-inset-junction смещает концы сегментов линий столбцов и строк в местах пересечения на одно и то же значение.
---

# rule-inset-junction

Экспериментальное сокращённое свойство **`rule-inset-junction`** позволяет сместить концы сегментов линий столбцов и строк в местах пересечения на одно и то же значение.

Свойство является сокращением для:

-   `column-rule-inset-junction`
-   [`row-rule-inset-junction`](row-rule-inset-junction.md)

## Синтаксис

```css
/* Ключевые слова */
rule-inset-junction: overlap-join;

/* Значения <length-percentage> */
rule-inset-junction: 0;
rule-inset-junction: 1em;
rule-inset-junction: -5px;
rule-inset-junction: -25%;

/* Два значения */
rule-inset-junction: 0 1em;
rule-inset-junction: -5px -25%;
rule-inset-junction: overlap-join 10px;

/* Общие значения */
rule-inset-junction: inherit;
rule-inset-junction: initial;
rule-inset-junction: revert;
rule-inset-junction: revert-layer;
rule-inset-junction: unset;
```

### Значения

`overlap-join`

: Сегмент пересечения продолжается через линию строки и вычисляется как половина `row-gap` плюс половина используемой `row-rule-width`.

`<length-percentage>`

: Размер смещения. Проценты считаются от конца пересечения: для сегментов столбцов это значение `row-gap`, для сегментов строк — значение `column-gap`.

## Описание

Сокращение задаёт [`row-rule-inset-junction`](row-rule-inset-junction.md) и `column-rule-inset-junction` одним и тем же значением.

Если указано одно значение, оба свойства получают это значение. Если указаны два значения, `-start` получает первое, а `-end` — второе. Положительные значения уменьшают сегмент, отрицательные значения и ключевое слово `overlap-join` увеличивают его. Значение по умолчанию — `0`.

Чтобы сместить и концы у края, и концы пересечения, свойства `rule-inset-junction` и [`rule-inset-cap`](rule-inset-cap.md) можно задать сокращением `rule-inset`.

## Спецификации

-   [CSS Gaps Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-rule-inset-junction)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.rule-inset-junction"></bndby-browser-compat>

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
    	<li>13</li>
    	<li>14</li>
    	<li>15</li>
    	<li>16</li>
    </ul>
    ```

=== "CSS"

    ```css
    ul {
    	display: grid;
    	grid-template-columns: repeat(5, auto);
    	list-style-type: "";
    	gap: 20px;
    	rule: 10px solid olive;
    	row-rule-color: palegoldenrod;
    	rule-break: intersection;
    	rule-inset-junction: 16px 0;
    }

    li:nth-of-type(7) {
    	grid-column-end: span 3;
    }
    ```

Линии разбиваются на каждом пересечении. Начало каждого пересечения смещается на `16px`, конец не смещается.

## Ссылки

-   Свойство [`rule-inset-junction`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/rule-inset-junction) <sup><small>MDN</small></sup>
-   [`rule-inset-cap`](rule-inset-cap.md)
-   [`row-rule-inset-junction`](row-rule-inset-junction.md)
-   [`rule-break`](rule-break.md)
-   [`rule-overlap`](rule-overlap.md)
-   [`rule-visibility-items`](rule-visibility-items.md)
-   [`rule`](rule.md)
