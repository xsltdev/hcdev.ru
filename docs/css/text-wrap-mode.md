---
description: Свойство text-wrap-mode управляет тем, переносится ли текст внутри элемента на новые строки.
---

# text-wrap-mode

Свойство **`text-wrap-mode`** управляет тем, переносится ли текст внутри элемента.

## Синтаксис

```css
/* Ключевые слова */
text-wrap-mode: wrap;
text-wrap-mode: nowrap;

/* Общие значения */
text-wrap-mode: inherit;
text-wrap-mode: initial;
text-wrap-mode: revert;
text-wrap-mode: revert-layer;
text-wrap-mode: unset;
```

### Значения

`wrap`

: Текст переносится на новые строки в подходящих местах (например, по пробелам в языках вроде английского), чтобы уменьшить переполнение. Это значение по умолчанию.

`nowrap`

: Текст не переносится на новые строки. Он выходит за пределы контейнера, а не переходит на новую строку.

## Описание

Свойство `text-wrap-mode` управляет переносом текста внутри элемента. Значения задают, можно ли переносить строки в точках мягкого переноса (`wrap`) или нельзя (`nowrap`).

При `nowrap` текст переполняет контейнер, а не разбивается на несколько строк. Поскольку у свойства [`overflow`](overflow.md) значение по умолчанию `visible`, содержимое, которое шире строчного размера контейнера, выходит за его пределы в строчном направлении. Чтобы вместо переполнения включить прокрутку в строчном направлении, задайте свойству [`overflow-inline`](overflow-inline.md) значение `auto` или `scroll`. Чтобы контейнер был не уже самого длинного слова, задайте [`min-inline-size`](min-inline-size.md) значение `min-content`.

При `wrap` содержимое переходит на новые строки по мере необходимости, переносясь в точках разрыва слов, например у `<wbr>` и дефисов, и в других языковых точках мягкого переноса. Свойство не мешает неразрывным фрагментам переполнять контейнер в строчном направлении, если они шире его строчного размера.

Свойство `text-wrap-mode` входит в два сокращения. Вместе со свойством [`white-space-collapse`](white-space-collapse.md) его можно задать сокращением [`white-space`](white-space.md). Его также можно задать и сбросить вместе со свойством [`text-wrap-style`](text-wrap-style.md) сокращением [`text-wrap`](text-wrap.md).

## Спецификации

-   [CSS Text Module Level 4](https://drafts.csswg.org/css-text-4/#text-wrap-mode)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.text-wrap-mode"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="wrap">CSS IS AWESOME</div>
    <div class="nowrap">CSS IS AWESOME</div>
    ```

=== "CSS"

    ```css
    div {
    	font-family: "Arial", sans-serif;
    	font-weight: bold;
    	font-size: 4rem;
    	box-sizing: border-box;
    	border: 0.25rem solid black;
    	padding: 0 4px;
    	width: 14rem;
    	margin: 1rem;
    }

    .wrap {
    	text-wrap-mode: wrap;
    }

    .nowrap {
    	text-wrap-mode: nowrap;
    }
    ```

В примере с `wrap` содержимое переходит на следующую строку, чтобы поместиться в блок. Слово «AWESOME» шире контейнера и не содержит точек мягкого переноса, поэтому оно выходит за край. В примере с `nowrap` содержимое не переносится и целиком остаётся на одной строке, переполняя контейнер.

## Ссылки

-   Свойство [`text-wrap-mode`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-wrap-mode) <sup><small>MDN</small></sup>
-   [`text-wrap`](text-wrap.md)
-   [`text-wrap-style`](text-wrap-style.md)
-   [`hyphens`](hyphens.md)
-   [`white-space`](white-space.md)
-   [`overflow`](overflow.md)
