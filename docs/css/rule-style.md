---
description: Экспериментальное сокращённое свойство rule-style задаёт стиль линий между столбцами и строками, устанавливая одинаковые значения для column-rule-style и row-rule-style.
---

# rule-style

Экспериментальное сокращённое свойство **`rule-style`** задаёт стиль линий, которые рисуются между столбцами и строками в многоколоночных grid-, flex- и многоколоночных раскладках, устанавливая стили линий столбцов и строк одним и тем же значением.

Свойство является сокращением для:

-   [`column-rule-style`](column-rule-style.md)
-   [`row-rule-style`](row-rule-style.md)

## Синтаксис

```css
/* Одно значение */
rule-style: none;
rule-style: hidden;
rule-style: dotted;
rule-style: dashed;
rule-style: solid;
rule-style: double;
rule-style: groove;
rule-style: ridge;
rule-style: inset;
rule-style: outset;

/* Несколько значений */
rule-style: groove, double, dashed;
rule-style: solid, repeat(5, ridge), solid;
rule-style: dotted, repeat(auto, inset, outset), dotted;

/* Общие значения */
rule-style: inherit;
rule-style: initial;
rule-style: revert;
rule-style: revert-layer;
rule-style: unset;
```

### Значения

`<line-style>`

: Одно из значений `none`, `hidden`, `dotted`, `dashed`, `solid`, `double`, `groove`, `ridge`, `inset` или `outset`. По умолчанию `none`.

`<repeat-line-style>`

: Функция `repeat()`, у которой первый аргумент — целое число `1` или больше, а последующие — значения `<line-style>`. Целое число задаёт, сколько раз повторить стили.

`<auto-repeat-line-style>`

: Функция `repeat()`, у которой первый аргумент — `auto`, а последующие — одно или несколько значений `<line-style>`. Стили повторяются столько раз, сколько нужно, чтобы заполнить линии, которые не заданы другими компонентами значения.

## Описание

Свойство задаёт стиль линий в зазорах между столбцами и строками многоколоночных, flex- и grid-контейнеров с более чем одним столбцом или строкой. Оно устанавливает [`column-rule-style`](column-rule-style.md) и [`row-rule-style`](row-rule-style.md) одним и тем же значением.

Вместе с [`rule-color`](rule-color.md) и [`rule-width`](rule-width.md) его можно задать сокращением [`rule`](rule.md).

Если указан один стиль, все линии столбцов и строк получают этот стиль. Если указано несколько стилей, они применяются в заданном порядке, а при нехватке значений список повторяется. Например, `rule-style: double, inset` делает нечётные линии `double`, а чётные — `inset`.

Функция `repeat()` с целым числом повторяет список стилей указанное число раз. Следующие декларации эквивалентны:

```css
rule-style: solid, outset, inset, outset, inset, outset, inset;
rule-style: solid, repeat(3, outset, inset);
```

Если стилей больше, чем зазоров, лишние значения игнорируются. Если зазоров больше, список повторяется.

С `auto` в `repeat()` стили заполняют линии, которые не заданы явно другими частями значения:

```css
rule-style: solid, repeat(auto, dotted), solid;
```

Первая и последняя линии будут `solid`, остальные — `dotted`. В значении `rule-style` допускается только одна функция `repeat(auto, <line-style>)`.

## Спецификации

-   [CSS Gaps Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-rule-style)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.rule-style"></bndby-browser-compat>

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
    	rule-width: thick;
    	rule-color: orange;
    	rule-style: dashed;
    }

    li {
    	text-align: center;
    	aspect-ratio: 1;
    }
    ```

## Ссылки

-   Свойство [`rule-style`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/rule-style) <sup><small>MDN</small></sup>
-   [`rule-color`](rule-color.md)
-   [`rule-width`](rule-width.md)
-   [`column-rule-style`](column-rule-style.md)
-   [`row-rule-style`](row-rule-style.md)
-   [`rule`](rule.md)
