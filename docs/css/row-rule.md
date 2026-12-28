---
description: Экспериментальное сокращённое свойство row-rule задаёт ширину, стиль и цвет линии между строками в многострочных grid-, flex- и многоколоночных раскладках.
---

# row-rule

Экспериментальное сокращённое свойство **`row-rule`** задаёт ширину, стиль и цвет линии, которая рисуется между строками в многострочных grid-, flex- и многоколоночных раскладках.

Свойство является сокращением для:

-   [`row-rule-color`](row-rule-color.md)
-   [`row-rule-style`](row-rule-style.md)
-   [`row-rule-width`](row-rule-width.md)

## Синтаксис

```css
/* Одно значение */
row-rule: dotted;
row-rule: solid 8px;
row-rule: solid blue;
row-rule: thick inset blue;

/* Несколько значений */
row-rule: groove, dashed, solid;
row-rule:
	dotted medium blue,
	dashed magenta 1px,
	outset green 5px;
row-rule:
	solid #0ff,
	repeat(3, dashed magenta 1px, outset green 5px);
row-rule:
	inset 3px yellow,
	repeat(auto, dashed magenta 1px, groove green 5px);

/* Общие значения */
row-rule: inherit;
row-rule: initial;
row-rule: revert;
row-rule: revert-layer;
row-rule: unset;
```

### Значения

Значение задаётся списком через запятую. Каждый элемент списка может быть одним из следующих типов.

`<gap-rule>`

: Одно, два или три значения из списка ниже в любом порядке.

-   `<'line-width'>` — `<line-width>`: положительная `<length>` или одно из ключевых слов `thin`, `medium`, `thick`. По умолчанию `medium`. См. [`row-rule-width`](row-rule-width.md).
-   `<'line-style'>` — `<line-style>`: одно из `none`, `hidden`, `dotted`, `dashed`, `solid`, `double`, `groove`, `ridge`, `inset` или `outset`. По умолчанию `none`. См. [`row-rule-style`](row-rule-style.md).
-   `<'color'>` — цвет линии. По умолчанию `currentcolor`. См. [`row-rule-color`](row-rule-color.md).

`<gap-repeat-rule>`

: Функция `repeat()`, у которой первый аргумент — целое число `1` или больше, а последующие — одно или несколько значений `<gap-rule>`. Целое число задаёт, сколько раз повторить список.

`<gap-auto-repeat-rule>`

: Функция `repeat()`, у которой первый аргумент — `auto`, а последующие — одно или несколько значений `<gap-rule>`. Список повторяется столько раз, сколько нужно, чтобы заполнить линии строк, которые не заданы другими компонентами значения.

## Описание

Свойство `row-rule` задаёт стиль линий в зазорах между строками многоколоночных, flex- и grid-контейнеров с более чем одной строкой. Вместе с сокращением [`column-rule`](column-rule.md) его можно задать сокращением [`rule`](rule.md).

Если указано одно значение `<gap-rule>`, все линии строк получают этот стиль. Например, `row-rule: dashed red 3px` делает все линии `dashed red 3px`.

Если указано несколько значений `<gap-rule>`, они применяются к линиям строк в заданном порядке. Если зазоров больше, чем значений, список повторяется. Например, при `row-rule: dashed red 3px, dotted blue 5px` нечётные линии будут `dashed red 3px`, а чётные — `dotted blue 5px`.

Функция `repeat()` с целым числом повторяет список `<gap-rule>` указанное число раз. Следующие декларации эквивалентны:

```css
row-rule:
	solid red 5px,
	outset blue 10px,
	inset green 1px,
	outset blue 10px,
	inset green 1px,
	outset blue 10px,
	inset green 1px;
row-rule:
	solid red 5px,
	repeat(3, outset blue 10px, inset green 1px);
```

Если стилей больше, чем зазоров, лишние значения игнорируются. Если зазоров больше, список повторяется.

Функция `repeat()` также принимает `auto` вместо положительного целого. Тогда значения `<gap-rule>` повторяются столько раз, сколько нужно, чтобы заполнить линии, которые не заданы явно другими частями значения:

```css
row-rule:
	solid red 5px,
	repeat(auto, dotted green 1px, dashed blue 1px),
	solid red 5px;
```

В этом случае первая и последняя линии строк будут `solid red 5px`, а остальные будут чередоваться между `dotted green 1px` и `dashed blue 1px`. В значении `row-rule` может быть не больше одной функции `repeat(auto, <gap-rule>)`.

## Спецификации

-   [CSS Gaps Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-row-rule)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.row-rule"></bndby-browser-compat>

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
    	row-rule: 3px red dashed;
    }
    ```

## Ссылки

-   Свойство [`row-rule`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/row-rule) <sup><small>MDN</small></sup>
-   [`row-rule-color`](row-rule-color.md)
-   [`row-rule-width`](row-rule-width.md)
-   [`row-rule-style`](row-rule-style.md)
-   [`column-rule`](column-rule.md)
-   [`rule`](rule.md)
