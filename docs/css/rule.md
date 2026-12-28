---
description: Экспериментальное сокращённое свойство rule задаёт ширину, стиль и цвет линий между строками и столбцами в многострочных grid-, flex- и многоколоночных раскладках.
---

# rule

Экспериментальное сокращённое свойство **`rule`** задаёт ширину, стиль и цвет линии, которая рисуется между строками и столбцами в многострочных grid-, flex- и многоколоночных раскладках, устанавливая одинаковые значения для линий столбцов и строк.

Свойство является сокращением для:

-   [`rule-color`](rule-color.md)
-   [`rule-style`](rule-style.md)
-   [`rule-width`](rule-width.md)

## Синтаксис

```css
/* Одно значение */
rule: dotted;
rule: solid 8px;
rule: solid blue;
rule: thick inset blue;

/* Несколько значений */
rule: groove, dashed, solid;
rule:
	dotted medium blue,
	dashed magenta 1px,
	outset green 5px;
rule:
	solid #0ff,
	repeat(3, dashed magenta 1px, outset green 5px);
rule:
	inset 3px yellow,
	repeat(auto, dashed magenta 1px, groove green 5px),
	inset 3px yellow;

/* Общие значения */
rule: inherit;
rule: initial;
rule: revert;
rule: revert-layer;
rule: unset;
```

### Значения

`<gap-rule>`

: Одно, два или три значения из списка ниже в любом порядке.

-   `<'line-width'>` — `<line-width>`: положительная `<length>` или одно из ключевых слов `thin`, `medium`, `thick`. По умолчанию `medium`. См. [`rule-width`](rule-width.md).
-   `<'line-style'>` — `<line-style>`: одно из `none`, `hidden`, `dotted`, `dashed`, `solid`, `double`, `groove`, `ridge`, `inset` или `outset`. По умолчанию `none`. См. [`rule-style`](rule-style.md).
-   `<'color'>` — цвет линии. По умолчанию `currentcolor`. См. [`rule-color`](rule-color.md).

`<gap-repeat-rule>`

: Функция `repeat()`, у которой первый аргумент — целое число `1` или больше, а последующие — одно или несколько значений `<gap-rule>`. Целое число задаёт, сколько раз повторить список.

`<gap-auto-repeat-rule>`

: Функция `repeat()`, у которой первый аргумент — `auto`, а последующие — одно или несколько значений `<gap-rule>`. Список повторяется столько раз, сколько нужно, чтобы заполнить линии, которые не заданы другими компонентами значения.

## Описание

Свойство `rule` задаёт стиль линий в зазорах между строками и столбцами многоколоночных, flex- и grid-контейнеров с более чем одной строкой или столбцом. Это сокращение для `rule-color`, `rule-style` и `rule-width`. Оно задаёт сокращения [`row-rule`](row-rule.md) и [`column-rule`](column-rule.md) одним и тем же значением.

Если указано одно значение `<gap-rule>`, все линии строк и столбцов получают этот стиль, цвет и размер. Например, `rule: dashed red 3px` делает все линии `dashed red 3px`.

Если указано несколько значений, они применяются в заданном порядке. Если зазоров больше, чем значений, список повторяется. Например, при `rule: dashed red 3px, dotted blue 5px` нечётные линии будут `dashed red 3px`, а чётные — `dotted blue 5px` в обоих направлениях.

Функция `repeat()` с целым числом повторяет список `<gap-rule>` указанное число раз. Следующие декларации эквивалентны:

```css
rule:
	solid red 5px,
	outset blue 10px,
	inset green 1px,
	outset blue 10px,
	inset green 1px,
	outset blue 10px,
	inset green 1px;
rule:
	solid red 5px,
	repeat(3, outset blue 10px, inset green 1px);
```

Если стилей больше, чем зазоров, лишние значения игнорируются. Если зазоров больше, список повторяется.

С `auto` в `repeat()` значения заполняют линии, которые не заданы явно другими частями значения:

```css
rule:
	solid red 5px,
	repeat(auto, dotted green 1px, dashed blue 1px),
	solid red 5px;
```

Первая и последняя линии строк и столбцов будут `solid red 5px`, остальные будут чередоваться. В значении `rule` может быть не больше одной функции `repeat(auto, <gap-rule>)`.

## Спецификации

-   [CSS Gaps Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-rule)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.rule"></bndby-browser-compat>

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
    	rule: dashed 3px magenta;
    }

    li {
    	text-align: center;
    	aspect-ratio: 1;
    }
    ```

## Ссылки

-   Свойство [`rule`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/rule) <sup><small>MDN</small></sup>
-   [`rule-color`](rule-color.md)
-   [`rule-width`](rule-width.md)
-   [`rule-style`](rule-style.md)
-   [`column-rule`](column-rule.md)
-   [`row-rule`](row-rule.md)
