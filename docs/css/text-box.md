---
description: Сокращённое свойство text-box задаёт обрезку лишнего вертикального пространства у блочного контейнера текстового элемента через text-box-trim и text-box-edge.
---

# text-box

Сокращённое свойство **`text-box`** соответствует свойствам [`text-box-trim`](text-box-trim.md) и [`text-box-edge`](text-box-edge.md), которые вместе задают, сколько пространства обрезать у начального и конечного краёв блочного контейнера текстового элемента в блочном направлении.

## Синтаксис

```css
/* Одно ключевое слово */
text-box: normal;

/* Одно ключевое слово text-box-edge */
text-box: trim-start text;
text-box: trim-both text;

/* Два ключевых слова text-box-edge */
text-box: trim-start cap alphabetic;
text-box: trim-both ex text;

/* Общие значения */
text-box: inherit;
text-box: initial;
text-box: revert;
text-box: revert-layer;
text-box: unset;
```

### Значения

Значение `text-box` может состоять из значения `text-box-trim` и значения `text-box-edge`, разделённых пробелом. Описание значений смотрите на страницах этих свойств.

Свойство `text-box` также принимает ключевое слово `normal`, которое эквивалентно `text-box: none auto`.

Если `text-box-trim` опущено, используется `trim-both`. Если `text-box-edge` опущено, используется `auto`.

## Описание

Высота содержимого, состоящего только из текста, зависит от высоты шрифта. В файлах цифровых шрифтов эта высота включает все символы, в том числе прописные буквы, верхние и нижние выносные элементы. У разных шрифтов разная базовая высота строки, поэтому строки с одним и тем же [`font-size`](font-size.md) дают строчные блоки разной высоты и меняют видимый интервал между строками.

Свойства `text-box` позволяют обрезать лишнее пространство у начального и конечного краёв блочного контейнера текстового элемента: межстрочный интервал у этих краёв и пространство, заложенное внутри шрифта. Так проще управлять интервалом текста в блочном направлении.

## Спецификации

-   [CSS Inline Layout Module Level 3](https://drafts.csswg.org/css-inline-3/#text-box-shorthand)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.text-box"></bndby-browser-compat>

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
    	border-top: 5px solid magenta;
    	border-bottom: 5px solid magenta;
    }

    .one {
    	text-box: trim-end cap alphabetic;
    }

    .two {
    	text-box: trim-both ex alphabetic;
    }
    ```

У первого абзаца `text-box: trim-end cap alphabetic` обрезает только нижний край по базовой линии; верхний край остаётся на уровне прописных букв, но не обрезается, потому что задано `trim-end`. У второго абзаца `text-box: trim-both ex alphabetic` обрезает верхний край по высоте строчных букв и нижний край по базовой линии. Верхняя и нижняя рамки показывают, сколько пространства обрезано.

## Ссылки

-   Свойство [`text-box`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-box) <sup><small>MDN</small></sup>
-   [`text-box-edge`](text-box-edge.md)
-   [`text-box-trim`](text-box-trim.md)
-   [`font-size`](font-size.md)
