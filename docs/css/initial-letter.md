---
description: Свойство initial-letter задаёт размер и посадку буквицы: опущенной, приподнятой или утопленной начальной буквы.
---

# initial-letter

Свойство **`initial-letter`** задаёт размер и посадку опущенных, приподнятых и утопленных начальных букв. Свойство применяется к псевдоэлементам [`::first-letter`](first-letter.md) и к строчным первым потомкам блочных контейнеров.

## Синтаксис

```css
/* Ключевое слово */
initial-letter: normal;

/* Одно значение */
initial-letter: 3; /* высота 3 строки, базовая линия на 3-й строке */
initial-letter: 1.5; /* высота 1.5 строки, базовая линия на 2-й строке */

/* Два значения */
initial-letter: 3 2; /* высота 3 строки, базовая линия на 2-й строке */
initial-letter: 3 1; /* высота 3 строки, базовая линия не меняется */

/* Общие значения */
initial-letter: inherit;
initial-letter: initial;
initial-letter: revert;
initial-letter: revert-layer;
initial-letter: unset;
```

### Значения

`normal`

: Специального эффекта буквицы нет. Текст ведёт себя как обычно.

`<number>`

: Размер начальной буквы в числе занимаемых строк. Отрицательные значения недопустимы.

`<integer>`

: На сколько строк опускается начальная буква при заданном размере. Значение должно быть больше нуля. Если опущено, берётся размер, округлённый вниз до ближайшего положительного целого.

## Спецификации

-   [CSS Inline Layout Module Level 3](https://drafts.csswg.org/css-inline/#sizing-drop-initials)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.initial-letter"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p class="normal">Начальная буква обычная</p>
    <p class="onefive">Начальная буква занимает 1.5 строки</p>
    <p class="three">Начальная буква занимает 3 строки</p>
    ```

=== "CSS"

    ```css
    .normal::first-letter {
    	-webkit-initial-letter: normal;
    	initial-letter: normal;
    }

    .onefive::first-letter {
    	-webkit-initial-letter: 1.5;
    	initial-letter: 1.5;
    }

    .three::first-letter {
    	-webkit-initial-letter: 3;
    	initial-letter: 3;
    }

    p {
    	outline: 1px dashed red;
    }
    ```

## Ссылки

-   Свойство [`initial-letter`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/initial-letter) <sup><small>MDN</small></sup>
-   [`::first-letter`](first-letter.md)
-   [`:first-child`](first-child.md)
