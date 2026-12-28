---
description: Свойство column-rule-break задаёт, разрываются ли линии колонок на сегменты в местах пересечения с промежутками рядов.
---

# column-rule-break

Свойство **`column-rule-break`** задаёт поведение разрыва линий колонок на сегменты там, где линии пересекают промежутки рядов. Свойство экспериментальное.

## Синтаксис

```css
/* Ключевые слова */
column-rule-break: none;
column-rule-break: normal;
column-rule-break: intersection;

/* Общие значения */
column-rule-break: inherit;
column-rule-break: initial;
column-rule-break: revert;
column-rule-break: revert-layer;
column-rule-break: unset;
```

### Значения

`none`

: Линии колонок не разрываются при пересечении промежутков рядов. Непрерывная линия рисуется на всю высоту контейнера от края до края.

`normal`

: В grid- и flex-контейнерах ведёт себя как `none`. В многоколоночной раскладке ведёт себя как `intersection`. Это значение по умолчанию.

`intersection`

: Линии колонок всегда разрываются при пересечении промежутков рядов. Сегменты начинаются и заканчиваются у краёв контейнера и промежутков.

## Описание

Линии колонок рисуются в промежутке колонок одним или несколькими сегментами: между соседними grid-элементами в разных колонках, между flex-элементами или flex-линиями в зависимости от `flex-direction`, либо между колонками многоколоночной раскладки.

Свойство определяет только сам факт разрыва. По умолчанию разрыв между сегментами равен высоте промежутка ряда. Если промежуток равен `0`, разрыв может быть незаметен. Концы сегментов можно сдвигать свойствами `column-rule-inset`.

При `column-rule-break: none` разрывов нет, линия непрерывна, а значения `column-rule-inset` влияют только на левый и правый края линии у края контейнера. При разрывах эти свойства влияют на начало и конец каждого сегмента.

Свойство можно задать вместе с `row-rule-break` сокращением `rule-break`.

Поведение по умолчанию зависит от типа контейнера. В grid сегменты по умолчанию проходят через пересечения, как при `none`. Во flex при горизонтальном письме и `flex-direction: row` или `row-reverse` линии разрываются на каждом промежутке ряда; при `column` или `column-reverse` линия по умолчанию непрерывна.

## Спецификации

-   [CSS Gap Decorations Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-column-rule-break)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.column-rule-break"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="grid">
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
    .grid {
    	display: grid;
    	grid-template-columns: repeat(3, 1fr);
    	gap: 20px;
    	rule: 5px solid blue;
    	row-rule-color: lightblue;
    	rule-overlap: column-over-row;
    	column-rule-break: intersection;
    }

    .grid > div {
    	border: 1px solid green;
    	background-color: lime;
    	height: 30px;
    }
    ```

Линии колонок разрываются на каждом пересечении с промежутком ряда. Разрыв равен высоте `row-gap`, в этом примере `20px`.

## Ссылки

-   Свойство [`column-rule-break`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/column-rule-break) <sup><small>MDN</small></sup>
-   [`column-rule`](column-rule.md)
-   [`column-rule-inset`](column-rule-inset.md)
-   [`column-rule-visibility-items`](column-rule-visibility-items.md)
