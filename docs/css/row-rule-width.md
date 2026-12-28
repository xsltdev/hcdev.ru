---
description: Экспериментальное свойство row-rule-width задаёт ширину линий между строками в многострочных grid-, flex- и многоколоночных раскладках.
---

# row-rule-width

Экспериментальное свойство **`row-rule-width`** задаёт ширину линий, которые рисуются между строками в многострочных grid-, flex- и многоколоночных раскладках.

## Синтаксис

```css
/* Ключевые слова */
row-rule-width: thin;
row-rule-width: medium;
row-rule-width: thick;
row-rule-width: thin, medium, thick;
row-rule-width: thick, repeat(5, thin), thick;
row-rule-width: thick, repeat(auto, thin, medium), thick;

/* Значения длины */
row-rule-width: 1px;
row-rule-width: 5px;
row-rule-width: 1px, 3px, 5px;
row-rule-width: 5px, repeat(auto, 1px), 10px, 15px;
row-rule-width: 5px, repeat(5, 1px, 3px), 5px;

/* Общие значения */
row-rule-width: inherit;
row-rule-width: initial;
row-rule-width: revert;
row-rule-width: revert-layer;
row-rule-width: unset;
```

### Значения

`<line-width>`

: Одно из ключевых слов `thin`, `medium` или `thick` либо положительная длина. По умолчанию `medium`.

`<repeat-line-width>`

: Функция `repeat()`, у которой первый аргумент — целое число `1` или больше, а последующие — одно или несколько значений `<line-width>`. Целое число задаёт, сколько раз повторить ширины.

`<auto-repeat-line-width>`

: Функция `repeat()`, у которой первый аргумент — `auto`, а последующие — одно или несколько значений `<line-width>`. Ширины повторяются столько раз, сколько нужно, чтобы заполнить линии строк, которые не заданы другими компонентами значения.

## Описание

Значение свойства — список через запятую из `<line-width>`, `<repeat-line-width>` и `<auto-repeat-line-width>`.

Свойства `row-rule-width`, [`row-rule-color`](row-rule-color.md) и [`row-rule-style`](row-rule-style.md) можно задать сокращением [`row-rule`](row-rule.md). Вместе с [`column-rule-width`](column-rule-width.md) его можно задать сокращением [`rule-width`](rule-width.md).

Если указана одна ширина, все линии получают эту ширину. Если указано несколько ширин, они применяются в заданном порядке, а при нехватке значений список повторяется. Например, `row-rule-width: thin, 1em` делает нечётные линии `thin`, а чётные — `1em`.

Функция `repeat()` с целым числом повторяет список ширин указанное число раз. Следующие декларации эквивалентны:

```css
row-rule-width: 1rem, thick, thin, thick, thin;
row-rule-width: 1rem, repeat(2, thick, thin);
```

Можно использовать любые значения `<line-width>`, включая пользовательские свойства и сложные вычисления длины:

```css
row-rule-width:
	1rem,
	repeat(
		2,
		min(calc(var(--base) - 3px), 10px),
		abs(calc(var(--secondary) - 30px))
	),
	thin;
```

Если ширин больше, чем зазоров, лишние значения игнорируются. Если зазоров больше, список повторяется.

С `auto` в `repeat()` ширины заполняют линии, которые не заданы явно другими частями значения:

```css
row-rule-width: thin, repeat(auto, medium), thin;
```

Первая и последняя линии будут `thin`, остальные — `medium`. В значении `row-rule-width` может быть не больше одной функции `repeat(auto, <width>)`.

## Спецификации

-   [CSS Gaps Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-row-rule-width)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.row-rule-width"></bndby-browser-compat>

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
    	row-rule-color: red;
    	row-rule-width: 3px;
    }
    ```

## Ссылки

-   Свойство [`row-rule-width`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/row-rule-width) <sup><small>MDN</small></sup>
-   [`row-rule-color`](row-rule-color.md)
-   [`row-rule-style`](row-rule-style.md)
-   [`column-rule-width`](column-rule-width.md)
-   [`row-rule`](row-rule.md)
-   [`rule-width`](rule-width.md)
-   [`rule`](rule.md)
