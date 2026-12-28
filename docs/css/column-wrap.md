---
description: Свойство column-wrap задаёт, как переносятся колонки, которые не помещаются в многоколоночной раскладке.
---

# column-wrap

Свойство **`column-wrap`** задаёт поведение переноса колонок, которые не помещаются в многоколоночной раскладке CSS. Свойство экспериментальное.

## Синтаксис

```css
/* Ключевые слова */
column-wrap: auto;
column-wrap: nowrap;
column-wrap: wrap;

/* Общие значения */
column-wrap: inherit;
column-wrap: initial;
column-wrap: revert;
column-wrap: revert-layer;
column-wrap: unset;
```

### Значения

`auto`

: Начальное значение. Если `column-height` контейнера задано длиной, `auto` разрешается в `wrap`, иначе — в `nowrap`.

`nowrap`

: Колонки переполняются в строчном направлении.

`wrap`

: Лишние колонки размещаются в новом ряду в блочном направлении.

## Описание

Свойство позволяет переносить колонки на новый ряд, когда они начинают выходить за ширину контейнера. Это удобнее для чтения, чем горизонтальная прокрутка лишних колонок.

Вместе с [`column-height`](column-height.md) свойство задаёт высоту колонок и переносит их на новый ряд у края контейнера. Из-за значения `auto` по умолчанию явно задавать `column-wrap` обычно не нужно.

## Спецификации

-   [CSS Multi-column Layout Module Level 2](https://drafts.csswg.org/css-multicol-2/#propdef-column-wrap)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.column-wrap"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <ol>
    	<li>One fish</li>
    	<li>Two fish</li>
    	<li>Red fish</li>
    	<li>Blue fish</li>
    	<li>Black fish</li>
    	<li>Blue fish</li>
    	<li>Old fish</li>
    	<li>New fish.</li>
    	<li>This one has a little star.</li>
    	<li>This one has a little car.</li>
    </ol>
    <p>-- Dr. Seuss</p>
    ```

=== "CSS"

    ```css
    ol {
    	column-width: 150px;
    	gap: 2em;
    	column-height: 3em;
    	column-wrap: wrap;
    }
    ```

При высоте колонок `3em` лишние колонки переносятся на следующий ряд.

## Ссылки

-   Свойство [`column-wrap`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/column-wrap) <sup><small>MDN</small></sup>
-   [`column-height`](column-height.md)
-   [`column-width`](column-width.md)
-   [`columns`](columns.md)
