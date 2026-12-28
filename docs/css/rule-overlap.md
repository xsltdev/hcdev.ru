---
description: Экспериментальное свойство rule-overlap указывает, какая линия рисуется сверху при пересечении линий столбцов и строк.
---

# rule-overlap

Экспериментальное свойство **`rule-overlap`** указывает, какая линия рисуется сверху, когда линии столбцов и строк пересекаются.

## Синтаксис

```css
/* Ключевые слова */
rule-overlap: row-over-column;
rule-overlap: column-over-row;

/* Общие значения */
rule-overlap: inherit;
rule-overlap: initial;
rule-overlap: revert;
rule-overlap: revert-layer;
rule-overlap: unset;
```

### Значения

`row-over-column`

: Линии строк рисуются поверх линий столбцов. Это значение по умолчанию.

`column-over-row`

: Линии столбцов рисуются поверх линий строк.

## Спецификации

-   [CSS Gaps Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-rule-overlap)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.rule-overlap"></bndby-browser-compat>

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
    	<li>17</li>
    	<li>18</li>
    	<li>19</li>
    	<li>20</li>
    </ul>
    ```

=== "CSS"

    ```css
    ul {
    	display: grid;
    	grid-template-columns: repeat(10, 1fr);
    	list-style-type: "";
    	gap: 20px;
    	row-rule: 20px solid palegoldenrod;
    	column-rule: 20px solid olive;
    	rule-overlap: column-over-row;
    }

    li {
    	text-align: center;
    	aspect-ratio: 1;
    	line-height: 1.5em;
    }
    ```

## Ссылки

-   Свойство [`rule-overlap`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/rule-overlap) <sup><small>MDN</small></sup>
-   [`rule-color`](rule-color.md)
-   [`rule-width`](rule-width.md)
-   [`rule-style`](rule-style.md)
-   [`column-rule`](column-rule.md)
-   [`row-rule`](row-rule.md)
-   [`rule-visibility-items`](rule-visibility-items.md)
