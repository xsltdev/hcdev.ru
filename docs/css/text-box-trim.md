---
description: Свойство text-box-trim указывает, какие края текстового содержимого обрезать у блочного контейнера текстового элемента.
---

# text-box-trim

Свойство **`text-box-trim`** указывает, какие из верхнего и нижнего краёв текстового содержимого обрезать у блочного контейнера текстового элемента.

## Синтаксис

```css
/* Ключевые слова */
text-box-trim: none;
text-box-trim: trim-both;
text-box-trim: trim-start;
text-box-trim: trim-end;

/* Общие значения */
text-box-trim: inherit;
text-box-trim: initial;
text-box-trim: revert;
text-box-trim: revert-layer;
text-box-trim: unset;
```

### Значения

`none`

: Значение по умолчанию. Пространство у текста не обрезается.

`trim-both`

: Обрезаются и начальный (верхний), и конечный (нижний) края.

`trim-start`

: Обрезается начальный (верхний) край.

`trim-end`

: Обрезается конечный (нижний) край.

## Описание

Вертикальные интервалы различаются у разных шрифтов, поэтому согласованный набор текста в вебе исторически был сложной задачей. Свойство `text-box-trim` вместе со свойством [`text-box-edge`](text-box-edge.md), которое задаёт, сколько пространства обрезать, упрощает согласованные вертикальные интервалы.

Высота содержимого, состоящего только из текста, зависит от высоты шрифта. В файлах цифровых шрифтов эта высота включает все символы, в том числе прописные буквы, верхние и нижние выносные элементы. У разных шрифтов разная базовая высота строки, поэтому строки с одним и тем же [`font-size`](font-size.md) дают строчные блоки разной высоты.

Свойство `text-box-trim` позволяет обрезать верхний и нижний края блочного контейнера текста и тем самым проще управлять интервалом в блочном направлении. Фактический объём обрезки задаёт свойство `text-box-edge`: например, верхний край можно обрезать по прописным или строчным буквам шрифта, а нижний — по базовой линии.

Оба свойства также можно задать сокращением [`text-box`](text-box.md).

## Спецификации

-   [CSS Inline Layout Module Level 3](https://drafts.csswg.org/css-inline-3/#text-box-trim)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.text-box-trim"></bndby-browser-compat>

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
    	text-box-edge: cap alphabetic;
    	border-top: 5px solid magenta;
    	border-bottom: 5px solid magenta;
    }

    .one {
    	text-box-trim: trim-end;
    }

    .two {
    	text-box-trim: trim-both;
    }
    ```

На обоих абзацах задано `text-box-edge: cap alphabetic`: верхний край обрезается до верха прописных букв, нижний — по базовой линии. У первого абзаца `trim-end` обрезает только нижний край, у второго `trim-both` обрезает и верхний, и нижний края.

## Ссылки

-   Свойство [`text-box-trim`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-box-trim) <sup><small>MDN</small></sup>
-   [`text-box`](text-box.md)
-   [`text-box-edge`](text-box-edge.md)
-   [`font-size`](font-size.md)
