---
description: Экспериментальное свойство row-rule-color задаёт цвета линий между строками в многострочных grid-, flex- и многоколоночных раскладках.
---

# row-rule-color

Экспериментальное свойство **`row-rule-color`** задаёт цвета линий, которые рисуются между строками в многострочных grid-, flex- и многоколоночных раскладках.

## Синтаксис

```css
/* Одно значение */
row-rule-color: red;
row-rule-color: rgb(192 56 78);
row-rule-color: transparent;
row-rule-color: hsl(0 100% 50% / 60%);
row-rule-color: var(--primaryColor);

/* Несколько значений */
row-rule-color: red, transparent;
row-rule-color: repeat(3, red), repeat(3, transparent);
row-rule-color: repeat(3, red), repeat(3, yellow, blue);
row-rule-color: red, repeat(auto, transparent), red;
row-rule-color: red, repeat(auto, blue, yellow), red;
row-rule-color: repeat(3, red), repeat(auto, transparent), repeat(3, red);

/* Общие значения */
row-rule-color: inherit;
row-rule-color: initial;
row-rule-color: revert;
row-rule-color: revert-layer;
row-rule-color: unset;
```

### Значения

`<line-color>`

: Цвет линии, любое допустимое значение `<color>`.

`<repeat-line-color>`

: Функция `repeat()`, у которой первый аргумент — целое число `1` или больше, а последующие — одно или несколько значений `<color>`. Целое число задаёт, сколько раз повторить цвета.

`<auto-repeat-line-color>`

: Функция `repeat()`, у которой первый аргумент — `auto`, а последующие — одно или несколько значений `<color>`. Цвета повторяются столько раз, сколько нужно, чтобы заполнить линии строк, которые не заданы другими компонентами значения.

## Описание

Значение свойства — список через запятую из `<line-color>`, `<repeat-line-color>` и `<auto-repeat-line-color>`.

Свойства `row-rule-color`, [`row-rule-width`](row-rule-width.md) и [`row-rule-style`](row-rule-style.md) можно задать сокращением [`row-rule`](row-rule.md). Вместе с [`column-rule-color`](column-rule-color.md) его можно задать сокращением [`rule-color`](rule-color.md).

Если указан один цвет, все линии получают этот цвет. Если указано несколько цветов, они применяются в заданном порядке, а при нехватке значений список повторяется. Например, `row-rule-color: blue, yellow` делает нечётные линии синими, а чётные — жёлтыми.

Функция `repeat()` с целым числом повторяет список цветов указанное число раз. Следующие декларации эквивалентны:

```css
row-rule-color: blue, yellow, red, yellow, red;
row-rule-color: blue, repeat(2, yellow, red);
```

Можно использовать любые допустимые цвета, включая функции цвета и пользовательские свойства. Например:

```css
row-rule-color:
	color-mix(in lch decreasing hue, var(--base) 0%, var(--mixin)),
	repeat(
		2,
		color-mix(in lch decreasing hue, var(--base) 100%, var(--mixin)),
		color-mix(in lch decreasing hue, var(--base) 58%, var(--mixin))
	);
```

Если цветов больше, чем зазоров, лишние значения игнорируются. Если зазоров больше, список повторяется.

С `auto` в `repeat()` цвета заполняют линии, которые не заданы явно другими частями значения:

```css
row-rule-color: blue, repeat(auto, yellow), red;
```

Первая линия будет синей, последняя — красной, остальные — жёлтыми. В значении `row-rule-color` может быть не больше одной функции `repeat(auto, <color>)`.

## Спецификации

-   [CSS Gaps Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-row-rule-color)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.row-rule-color"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <ul>
    	<li>Simone Biles + Jonathan Owens</li>
    	<li>Serena Williams + Venus Williams</li>
    	<li>Aaron Judge + Giancarlo Stanton</li>
    	<li>LeBron James + Dwyane Wade</li>
    	<li>Xavi Hernandez + Andres Iniesta</li>
    	<li>Kerri Walsh + Misty May Treanor</li>
    </ul>
    ```

=== "CSS"

    ```css
    ul {
    	display: flex;
    	flex-flow: column;
    	gap: 5px;
    	row-rule-style: dashed;
    	row-rule-width: 3px;
    	row-rule-color: blue;
    }
    ```

## Ссылки

-   Свойство [`row-rule-color`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/row-rule-color) <sup><small>MDN</small></sup>
-   [`row-rule-width`](row-rule-width.md)
-   [`row-rule-style`](row-rule-style.md)
-   [`column-rule-color`](column-rule-color.md)
-   [`row-rule`](row-rule.md)
-   [`rule-color`](rule-color.md)
-   [`rule`](rule.md)
