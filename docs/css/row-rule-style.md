---
description: Экспериментальное свойство row-rule-style задаёт стиль линий между строками в многострочных grid-, flex- и многоколоночных раскладках.
---

# row-rule-style

Экспериментальное свойство **`row-rule-style`** задаёт стиль линий, которые рисуются между строками в многострочных grid-, flex- и многоколоночных раскладках.

## Синтаксис

```css
/* Одно значение */
row-rule-style: none;
row-rule-style: hidden;
row-rule-style: dotted;

/* Несколько значений */
row-rule-style: groove, dashed, solid;
row-rule-style: double, repeat(5, ridge), double;
row-rule-style: solid, repeat(auto, inset, outset), solid;

/* Общие значения */
row-rule-style: inherit;
row-rule-style: initial;
row-rule-style: revert;
row-rule-style: revert-layer;
row-rule-style: unset;
```

### Значения

`<line-style>`

: Одно из значений `none`, `hidden`, `dotted`, `dashed`, `solid`, `double`, `groove`, `ridge`, `inset` или `outset`. По умолчанию `none`.

`<repeat-line-style>`

: Функция `repeat()`, у которой первый аргумент — целое число `1` или больше, а последующие — значения `<line-style>`. Целое число задаёт, сколько раз повторить стили.

`<auto-repeat-line-style>`

: Функция `repeat()`, у которой первый аргумент — `auto`, а последующие — одно или несколько значений `<line-style>`. Стили повторяются столько раз, сколько нужно, чтобы заполнить линии строк, которые не заданы другими компонентами значения.

## Описание

Значение свойства — список через запятую из `<line-style>`, `<repeat-line-style>` и `<auto-repeat-line-style>`.

Свойства `row-rule-style`, [`row-rule-color`](row-rule-color.md) и [`row-rule-width`](row-rule-width.md) можно задать сокращением [`row-rule`](row-rule.md). Вместе с [`column-rule-style`](column-rule-style.md) его можно задать сокращением [`rule-style`](rule-style.md).

Если указан один стиль, все линии получают этот стиль. Если указано несколько стилей, они применяются в заданном порядке, а при нехватке значений список повторяется. Например, `row-rule-style: dashed, dotted` делает нечётные линии `dashed`, а чётные — `dotted`.

Функция `repeat()` с целым числом повторяет список стилей указанное число раз. Следующие декларации эквивалентны:

```css
row-rule-style: solid, outset, inset, outset, inset;
row-rule-style: solid, repeat(2, outset, inset);
```

Если стилей больше, чем зазоров, лишние значения игнорируются. Если зазоров больше, список повторяется.

С `auto` в `repeat()` стили заполняют линии, которые не заданы явно другими частями значения:

```css
row-rule-style: solid, repeat(auto, dotted), solid;
```

Первая и последняя линии будут `solid`, остальные — `dotted`. В значении `row-rule-style` допускается только одна функция `repeat(auto, <line-style>)`.

## Спецификации

-   [CSS Gaps Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-row-rule-style)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.row-rule-style"></bndby-browser-compat>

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
    	row-rule-width: 3px;
    	row-rule-color: red;
    	row-rule-style: dashed;
    }
    ```

## Ссылки

-   Свойство [`row-rule-style`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/row-rule-style) <sup><small>MDN</small></sup>
-   [`row-rule-color`](row-rule-color.md)
-   [`row-rule-width`](row-rule-width.md)
-   [`column-rule-style`](column-rule-style.md)
-   [`row-rule`](row-rule.md)
-   [`rule-style`](rule-style.md)
-   [`rule`](rule.md)
