---
description: Свойство caret-animation включает или отключает мигание текстового курсора в редактируемых элементах.
---

# caret-animation

Свойство **`caret-animation`** включает или отключает мигание **текстового курсора** — видимого маркера в редактируемых элементах, который показывает, куда будет вставлен или откуда будет удалён следующий символ. Свойство экспериментальное.

Свойство `caret-animation` можно задать и в составе сокращения [`caret`](caret.md).

!!!note "Примечание"

	Если к курсору применяется собственная анимация, стандартное мигание лучше отключить, чтобы оно не мешало анимации.

## Синтаксис

```css
/* Ключевые слова */
caret-animation: auto;
caret-animation: manual;

/* Общие значения */
caret-animation: inherit;
caret-animation: initial;
caret-animation: revert;
caret-animation: revert-layer;
caret-animation: unset;
```

### Значения

`auto`

: Курсор мигает. Это начальное значение.

`manual`

: Курсор не мигает.

## Спецификации

-   [CSS Basic User Interface Module Level 4](https://drafts.csswg.org/css-ui/#propdef-caret-animation)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.caret-animation"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p contenteditable="true">
    	Курсор мигает, потому что caret-animation равно auto.
    </p>
    <p contenteditable="true">
    	Курсор не мигает, потому что caret-animation равно manual.
    </p>
    ```

=== "CSS"

    ```css
    p {
    	caret-color: red;
    }

    p:first-of-type {
    	caret-animation: auto;
    }

    p:last-of-type {
    	caret-animation: manual;
    }
    ```

Поставьте фокус в оба абзаца, чтобы сравнить поведение курсора.

## Ссылки

-   Свойство [`caret-animation`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/caret-animation) <sup><small>MDN</small></sup>
-   [`caret`](caret.md)
-   [`caret-color`](caret-color.md)
-   [`caret-shape`](caret-shape.md)
