---
description: Свойство column-height задаёт высоту колонок в многоколоночной раскладке CSS.
---

# column-height

Свойство **`column-height`** задаёт высоту колонок в многоколоночной раскладке CSS. Свойство экспериментальное.

## Синтаксис

```css
/* Ключевое слово */
column-height: auto;

/* Значение <length> */
column-height: 300px;
column-height: 25em;
column-height: 70vh;

/* Общие значения */
column-height: inherit;
column-height: initial;
column-height: revert;
column-height: revert-layer;
column-height: unset;
```

### Значения

`auto`

: Начальное значение. Если у контейнера задана высота, колонки вырастают до этой высоты и при нехватке места переполняются в сторону. Если высота контейнера не задана, содержимое равномерно распределяется между колонками.

`<length>`

: Высота колонок. Значение должно быть неотрицательным.

## Описание

Свойство полезно, когда колонки заданы через [`column-count`](column-count.md) или [`column-width`](column-width.md), а высоту нужно ограничить ради удобства чтения.

Без `column-height` читателю приходится прокручивать колонку до конца и возвращаться к началу следующей. Фиксированная высота контейнера тоже не всегда удобна: лишние колонки уходят в сторону, и появляется прокрутка по строчной оси.

Вместе с [`column-wrap`](column-wrap.md) свойство позволяет задать высоту колонок и переносить их на новый ряд, когда достигнут край контейнера.

Значение `column-wrap` по умолчанию равно `auto`. Оно разрешается в `wrap`, если `column-height` задано длиной, и в `nowrap`, если `column-height` равно `auto`. Поэтому явно задавать `column-wrap` обычно не нужно.

Свойства `column-height`, `column-count` и `column-width` можно задать сокращением [`columns`](columns.md).

## Спецификации

-   [CSS Multi-column Layout Module Level 2](https://drafts.csswg.org/css-multicol-2/#propdef-column-height)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.column-height"></bndby-browser-compat>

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
    	<li>Say! What a lot</li>
    	<li>Of fish there are.</li>
    </ol>
    <p>-- Dr. Seuss</p>
    ```

=== "CSS"

    ```css
    ol {
    	column-width: 150px;
    	gap: 2em;
    	column-height: 3em;
    }
    ```

Колонки получают высоту `3em` и переносятся на новые ряды, потому что `column-wrap: auto` при такой высоте разрешается в `wrap`.

## Ссылки

-   Свойство [`column-height`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/column-height) <sup><small>MDN</small></sup>
-   [`column-wrap`](column-wrap.md)
-   [`column-width`](column-width.md)
-   [`column-count`](column-count.md)
-   [`columns`](columns.md)
