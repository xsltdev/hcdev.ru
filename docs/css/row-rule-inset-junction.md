---
description: Экспериментальное сокращённое свойство row-rule-inset-junction смещает левый и правый концы сегментов линий строк в местах пересечения с другими сегментами.
---

# row-rule-inset-junction

Экспериментальное сокращённое свойство **`row-rule-inset-junction`** позволяет сместить оба конца сегментов линий строк, которые являются концами пересечения: концами в местах пересечения зазоров, где сегменты линий встречаются.

Свойство является сокращением для:

-   [`row-rule-inset-junction-end`](row-rule-inset-junction-end.md)
-   [`row-rule-inset-junction-start`](row-rule-inset-junction-start.md)

## Синтаксис

```css
/* Ключевые слова */
row-rule-inset-junction: overlap-join;

/* Значения <length-percentage> */
row-rule-inset-junction: 0;
row-rule-inset-junction: 1em;
row-rule-inset-junction: -5px;
row-rule-inset-junction: -25%;

/* Два значения */
row-rule-inset-junction: 0 1em;
row-rule-inset-junction: -5px -25%;
row-rule-inset-junction: overlap-join 10px;

/* Общие значения */
row-rule-inset-junction: inherit;
row-rule-inset-junction: initial;
row-rule-inset-junction: revert;
row-rule-inset-junction: revert-layer;
row-rule-inset-junction: unset;
```

### Значения

`overlap-join`

: Сегмент пересечения продолжается через линию столбца и вычисляется как половина `column-gap` плюс половина используемой `column-rule-width`.

`<length-percentage>`

: Размер смещения. Проценты считаются от конца пересечения, то есть от значения `column-gap`.

## Описание

Сокращение задаёт `row-rule-inset-junction-start` и `row-rule-inset-junction-end`, смещая начальный и конечный края концов пересечения слева и справа сегментов линий строк (или справа и слева в языках с письмом справа налево).

Если указано одно значение, оба свойства получают это значение. Если указаны два значения, `-start` получает первое, а `-end` — второе. Положительные значения уменьшают сегмент, отрицательные значения и ключевое слово `overlap-join` увеличивают его. Значение по умолчанию — `0`.

Свойства `row-rule-inset-junction` и `column-rule-inset-junction` можно задать сокращением [`rule-inset-junction`](rule-inset-junction.md). Свойства `row-rule-inset-junction` и [`row-rule-inset-cap`](row-rule-inset-cap.md) можно задать сокращением [`row-rule-inset`](row-rule-inset.md). Все концы сегментов можно задать сокращением `rule-inset`.

## Спецификации

-   [CSS Gaps Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-row-rule-inset-junction)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.row-rule-inset-junction"></bndby-browser-compat>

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
    	list-style-type: "";
    	gap: 20px;
    	rule: 10px solid olive;
    	column-rule-color: palegoldenrod;
    	row-rule-break: intersection;
    	row-rule-inset-junction: 16px 0;
    }

    li:nth-of-type(8) {
    	grid-column-end: span 3;
    }
    ```

Линии строк разбиваются на каждом пересечении. Без разрыва не было бы сегментов пересечения. Начало каждого пересечения смещается на `16px`, конец не смещается.

## Ссылки

-   Свойство [`row-rule-inset-junction`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/row-rule-inset-junction) <sup><small>MDN</small></sup>
-   [`row-rule-inset-cap`](row-rule-inset-cap.md)
-   [`row-rule-inset`](row-rule-inset.md)
-   [`rule-inset-junction`](rule-inset-junction.md)
-   [`row-rule-break`](row-rule-break.md)
-   [`rule-overlap`](rule-overlap.md)
-   [`rule-visibility-items`](rule-visibility-items.md)
