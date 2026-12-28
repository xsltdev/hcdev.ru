---
description: Свойство text-box-edge задаёт, до каких метрик шрифта обрезать пространство у блочного контейнера текстового элемента.
---

# text-box-edge

Свойство **`text-box-edge`** задаёт, сколько пространства обрезать у блочного контейнера текстового элемента.

## Синтаксис

```css
/* Одно ключевое слово */
text-box-edge: auto;
text-box-edge: text;

/* Два значения <text-edge> */
text-box-edge: text text;
text-box-edge: text alphabetic;
text-box-edge: cap alphabetic;
text-box-edge: ex text;

/* Общие значения */
text-box-edge: inherit;
text-box-edge: initial;
text-box-edge: revert;
text-box-edge: revert-layer;
text-box-edge: unset;
```

### Значения

Значение свойства `text-box-edge` задаётся как `auto` или как значение `<text-edge>`:

`auto`

: Значение по умолчанию. Эквивалентно значению `text`.

`<text-edge>`

: Одно или два ключевых слова, задающих положение верхнего и нижнего краёв, до которых обрезается блочный контейнер текстового элемента.

-   Если указаны два значения, первое задаёт обрезку начального (верхнего) края текста в блочном направлении, а второе — конечного (нижнего) края.
-   Допустимые значения для верхнего края: `text`, `cap` и `ex`.
-   Допустимые значения для нижнего края: `text` и `alphabetic`.
-   Если указано одно значение, оно задаёт обрезку и верхнего, и нижнего края. Сейчас единственное допустимое одиночное значение — `text`.

## Описание

Вертикальные интервалы различаются у разных шрифтов, поэтому согласованный набор текста в вебе исторически был сложной задачей. Свойство `text-box-edge` вместе со свойством [`text-box-trim`](text-box-trim.md), которое указывает, с каких краёв обрезать пространство, упрощает такую вёрстку. Свойство `text-box-edge` не действует, если `text-box-trim` не задано или равно `none`.

Высота содержимого, состоящего только из текста, зависит от высоты шрифта. В файлах цифровых шрифтов эта высота включает все символы, в том числе прописные буквы, верхние и нижние выносные элементы. У разных шрифтов разная базовая высота строки, поэтому строки с одним и тем же [`font-size`](font-size.md) дают строчные блоки разной высоты.

Свойство `text-box-edge` позволяет обрезать пространство у начального и/или конечного края блочного контейнера текста: межстрочный интервал у этих краёв и пространство, заложенное внутри шрифта. Для этого задаётся значение `<text-edge>`, которое указывает верхний и нижний края обрезки.

Какие края обрезать, задаёт свойство `text-box-trim`: можно обрезать верхний край, нижний край или оба. Оба свойства также можно задать сокращением [`text-box`](text-box.md).

## Спецификации

-   [CSS Inline Layout Module Level 3](https://drafts.csswg.org/css-inline-3/#text-box-edge)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.text-box-edge"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p class="one">This is .one</p>
    <p class="two">This is .two</p>
    ```

=== "CSS"

    ```css
    p {
    	margin: 0;
    	font-size: 6rem;
    	font-weight: bold;
    	text-box-trim: trim-both;
    	border-top: 5px solid magenta;
    	border-bottom: 5px solid magenta;
    }

    .one {
    	text-box-edge: cap alphabetic;
    }

    .two {
    	text-box-edge: ex alphabetic;
    }
    ```

Для горизонтального письма чаще всего используют `cap alphabetic` и `ex alphabetic`. Значение `cap` обрезает верхний край до верха прописных букв, а `ex` — до высоты строчных букв. В обоих случаях `alphabetic` обрезает нижний край по базовой линии. На обоих абзацах задано `text-box-trim: trim-both`, поэтому обрезаются и начальный, и конечный края.

## Ссылки

-   Свойство [`text-box-edge`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-box-edge) <sup><small>MDN</small></sup>
-   [`text-box`](text-box.md)
-   [`text-box-trim`](text-box-trim.md)
-   [`font-size`](font-size.md)
