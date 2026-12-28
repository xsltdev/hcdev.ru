---
description: Экспериментальное свойство row-rule-break задаёт, разбиваются ли линии строк на сегменты в местах пересечения с зазорами столбцов.
---

# row-rule-break

Экспериментальное свойство **`row-rule-break`** задаёт поведение разбиения линий строк на сегменты в местах, где линии строк пересекают зазоры столбцов.

## Синтаксис

```css
/* Ключевые слова */
row-rule-break: none;
row-rule-break: normal;
row-rule-break: intersection;

/* Общие значения */
row-rule-break: inherit;
row-rule-break: initial;
row-rule-break: revert;
row-rule-break: revert-layer;
row-rule-break: unset;
```

### Значения

`none`

: Линии строк не разбиваются при пересечении зазоров столбцов: непрерывная линия рисуется на всю ширину контейнера от края до края.

`normal`

: В grid-, flex-контейнерах и многоколоночной раскладке ведёт себя как `none`. Это значение по умолчанию.

`intersection`

: Линии строк всегда разбиваются при пересечении зазоров столбцов. Сегменты начинаются и заканчиваются на краях контейнера и зазоров.

## Описание

Линии строк рисуются в зазоре строки как один или несколько сегментов: между соседними элементами сетки в разных строках, между flex-элементами или flex-линиями в зависимости от `flex-direction`, либо между соседними рядами колонок в многоколоночной раскладке, когда `column-height` создаёт несколько рядов.

Свойство `row-rule-break` определяет только то, происходит ли разрыв. По умолчанию промежуток между сегментами равен ширине зазора столбца, потому что каждый сегмент начинается и заканчивается на краю зазора или контейнера. Если зазор равен `0`, разрыв может быть незаметен. Положение концов можно изменить свойствами `row-rule-inset`.

Если `row-rule-break` равно `none`, разрывов нет, линия непрерывна, и значения `row-rule-inset` влияют только на левый и правый края контейнера. При наличии разрывов свойства `row-rule-inset` влияют на начало и конец каждого сегмента.

Свойства `row-rule-break` и `column-rule-break` можно задать сокращением [`rule-break`](rule-break.md).

В grid-контейнерах по умолчанию сегменты линий строк проходят через видимые пересечения. Значение `row-rule-break: intersection` заставляет сегменты разрываться на каждом зазоре столбца.

В flexbox при `flex-direction: row` или `row-reverse` в горизонтальном режиме письма линия строки непрерывна, а сегменты столбцов начинаются и заканчиваются на краю зазоров строк. При `column` или `column-reverse` непрерывна линия столбца, а сегменты строк начинаются и заканчиваются на краю зазоров столбцов. Значение `intersection` влияет на линии строк только в сценариях `row` и `row-reverse`.

В многоколоночных контейнерах значение по умолчанию `normal` ведёт себя как `none`.

## Спецификации

-   [CSS Gaps Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-row-rule-break)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.row-rule-break"></bndby-browser-compat>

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
    	grid-template-columns: repeat(8, 1fr);
    	list-style-type: none;
    	gap: 20px;
    	row-rule: 10px solid olive;
    	column-rule: 10px solid palegoldenrod;
    	row-rule-break: intersection;
    }
    ```

При увеличении `column-gap` промежутки между сегментами строк растут. При `column-gap: 0px` оформление строк выглядит непрерывным, но сегменты по-прежнему начинаются и заканчиваются на зазоре, поэтому смещения `row-rule-inset` всё равно применяются.

## Ссылки

-   Свойство [`row-rule-break`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/row-rule-break) <sup><small>MDN</small></sup>
-   [`rule-break`](rule-break.md)
-   [`row-rule-inset`](row-rule-inset.md)
-   [`rule-overlap`](rule-overlap.md)
-   [`rule-visibility-items`](rule-visibility-items.md)
-   [`rule`](rule.md)
