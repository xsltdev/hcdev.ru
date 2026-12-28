---
description: Экспериментальное сокращённое свойство rule-width задаёт ширину линий в зазорах многострочных grid-, flex- и многоколоночных раскладок, устанавливая одинаковые значения для линий столбцов и строк.
---

# rule-width

Экспериментальное сокращённое свойство **`rule-width`** задаёт ширину линий, которые рисуются в зазорах многострочных grid-, flex- и многоколоночных раскладок, устанавливая ширину линий столбцов и строк одним и тем же значением.

Свойство является сокращением для:

-   [`column-rule-width`](column-rule-width.md)
-   [`row-rule-width`](row-rule-width.md)

## Синтаксис

```css
/* Ключевые слова */
rule-width: thin;
rule-width: medium;
rule-width: thick;
rule-width: thin, medium, thick;
rule-width: thick, repeat(5, thin), thick;
rule-width: thick, repeat(auto, thin, medium), thick;

/* Значения длины */
rule-width: 1px;
rule-width: 5px;
rule-width: 1px, 3px, 5px;
rule-width: 5px, repeat(auto, 1px), 10px, 15px;
rule-width: 5px, repeat(5, 1px, 3px), 5px;

/* Общие значения */
rule-width: inherit;
rule-width: initial;
rule-width: revert;
rule-width: revert-layer;
rule-width: unset;
```

### Значения

`<line-width>`

: Одно из ключевых слов `thin`, `medium` или `thick` либо положительная длина. По умолчанию `medium`.

`<repeat-line-width>`

: Функция `repeat()`, у которой первый аргумент — целое число `1` или больше, а последующие — одно или несколько значений `<line-width>`. Целое число задаёт, сколько раз повторить ширины.

`<auto-repeat-line-width>`

: Функция `repeat()`, у которой первый аргумент — `auto`, а последующие — одно или несколько значений `<line-width>`. Ширины повторяются столько раз, сколько нужно, чтобы заполнить линии, которые не заданы другими компонентами значения.

## Описание

Свойство задаёт ширину линий в зазорах между столбцами и строками многоколоночных, flex- и grid-контейнеров с более чем одной строкой или столбцом.

Вместе с [`rule-color`](rule-color.md) и [`rule-style`](rule-style.md) его можно задать сокращением [`rule`](rule.md).

Если указана одна ширина, все линии получают эту ширину. Если указано несколько ширин, они применяются в заданном порядке, а при нехватке значений список повторяется. Например, `rule-width: thin, 1em` делает нечётные горизонтальные и вертикальные линии `thin`, а чётные — `1em`.

Функция `repeat()` с целым числом повторяет список ширин указанное число раз. Следующие декларации эквивалентны:

```css
rule-width: 1rem, thick, thin, thick, thin, thick, thin;
rule-width: 1rem, repeat(3, thick, thin);
```

С `auto` в `repeat()` ширины заполняют линии, которые не заданы явно другими частями значения:

```css
rule-width: thin, repeat(auto, medium), thin;
```

Первая и последняя линии столбцов и строк будут `thin`, остальные — `medium`. В значении `rule-width` может быть не больше одной функции `repeat(auto, <width>)`.

## Спецификации

-   [CSS Gaps Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-rule-width)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.rule-width"></bndby-browser-compat>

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
    	list-style-type: none;
    	gap: 5px;
    	rule-style: dashed;
    	rule-color: red;
    	rule-width: 3px;
    }

    li {
    	text-align: center;
    	aspect-ratio: 1;
    }
    ```

## Ссылки

-   Свойство [`rule-width`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/rule-width) <sup><small>MDN</small></sup>
-   [`rule-color`](rule-color.md)
-   [`rule-style`](rule-style.md)
-   [`column-rule-width`](column-rule-width.md)
-   [`row-rule-width`](row-rule-width.md)
-   [`rule`](rule.md)
