---
description: Экспериментальное сокращённое свойство rule-color задаёт цвета линий между столбцами и строками, устанавливая одинаковые значения для column-rule-color и row-rule-color.
---

# rule-color

Экспериментальное сокращённое свойство **`rule-color`** задаёт цвета линий, которые рисуются между столбцами и строками в многоколоночных grid-, flex- и многоколоночных раскладках, устанавливая цвета линий столбцов и строк одним и тем же значением.

Свойство является сокращением для:

-   [`column-rule-color`](column-rule-color.md)
-   [`row-rule-color`](row-rule-color.md)

## Синтаксис

```css
/* Одно значение <color> */
rule-color: purple;
rule-color: rgb(192 56 78);
rule-color: transparent;
rule-color: hsl(0 100% 50% / 60%);

/* Несколько значений */
rule-color: purple, magenta;
rule-color: repeat(3, purple), repeat(3, transparent);
rule-color: repeat(3, purple), repeat(3, yellow, blue);
rule-color: purple, repeat(auto, transparent), purple;
rule-color: purple, repeat(auto, blue, yellow), purple;
rule-color: repeat(3, purple), repeat(auto, transparent), repeat(3, purple);

/* Общие значения */
rule-color: inherit;
rule-color: initial;
rule-color: revert;
rule-color: revert-layer;
rule-color: unset;
```

### Значения

`<line-color>`

: Цвет линии, любое допустимое значение `<color>`.

`<repeat-line-color>`

: Функция `repeat()`, у которой первый аргумент — целое число `1` или больше, а последующие — одно или несколько значений `<color>`. Целое число задаёт, сколько раз повторить цвета.

`<auto-repeat-line-color>`

: Функция `repeat()`, у которой первый аргумент — `auto`, а последующие — одно или несколько значений `<color>`. Цвета повторяются столько раз, сколько нужно, чтобы заполнить линии, которые не заданы другими компонентами значения.

## Описание

Свойство задаёт цвета линий в зазорах между столбцами и строками многоколоночных, flex- и grid-контейнеров с более чем одним столбцом или строкой. Оно устанавливает [`row-rule-color`](row-rule-color.md) и [`column-rule-color`](column-rule-color.md) одним и тем же значением.

Вместе с [`rule-width`](rule-width.md) и [`rule-style`](rule-style.md) его можно задать сокращением [`rule`](rule.md).

Если указан один цвет, все линии получают этот цвет. Если указано несколько цветов, они применяются в заданном порядке, а при нехватке значений список повторяется. Например, `rule-color: red, yellow` делает нечётные линии красными, а чётные — жёлтыми.

Функция `repeat()` с целым числом повторяет список цветов указанное число раз. Следующие декларации эквивалентны:

```css
rule-color: blue, yellow, red, yellow, red, yellow, red;
rule-color: blue, repeat(3, yellow, red);
```

Можно использовать любые допустимые цвета, включая функции вроде `color-mix()` и пользовательские свойства. Например:

```css
rule-color:
	color-mix(in lch decreasing hue, var(--base) 0%, var(--mixin)),
	repeat(
		3,
		color-mix(in lch decreasing hue, var(--base) 58%, var(--mixin)),
		color-mix(in lch increasing hue, var(--base) 58%, var(--mixin))
	),
	color-mix(in lch decreasing hue, var(--base) 100%, var(--mixin));
```

Если цветов больше, чем зазоров, лишние значения игнорируются. Если цветов меньше, список повторяется.

С `auto` в `repeat()` цвета заполняют линии, которые не заданы явно другими частями значения:

```css
rule-color: blue, repeat(auto, yellow), red;
```

Первая линия столбца и строки будет синей, последняя — красной, остальные — жёлтыми. В значении `rule-color` может быть не больше одной функции `repeat(auto, <color>)`.

## Спецификации

-   [CSS Gaps Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-rule-color)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.rule-color"></bndby-browser-compat>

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
    	rule-width: medium;
    	rule-color: #22bb22;
    }

    li {
    	text-align: center;
    	aspect-ratio: 1;
    }
    ```

## Ссылки

-   Свойство [`rule-color`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/rule-color) <sup><small>MDN</small></sup>
-   [`rule-width`](rule-width.md)
-   [`rule-style`](rule-style.md)
-   [`row-rule-color`](row-rule-color.md)
-   [`column-rule-color`](column-rule-color.md)
-   [`rule`](rule.md)
