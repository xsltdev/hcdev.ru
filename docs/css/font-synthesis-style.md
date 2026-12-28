---
description: Свойство font-synthesis-style разрешает или запрещает браузеру синтезировать наклонное начертание, если его нет в семействе шрифта.
---

# font-synthesis-style

Свойство **`font-synthesis-style`** указывает, может ли браузер синтезировать наклонное начертание, если его нет в семействе шрифта.

Часто удобнее управлять всеми видами синтеза через сокращение [`font-synthesis`](font-synthesis.md).

## Синтаксис

```css
/* Ключевые слова */
font-synthesis-style: auto;
font-synthesis-style: none;
font-synthesis-style: oblique-only;

/* Общие значения */
font-synthesis-style: inherit;
font-synthesis-style: initial;
font-synthesis-style: revert;
font-synthesis-style: revert-layer;
font-synthesis-style: unset;
```

### Значения

`auto`

: Браузер может синтезировать отсутствующее наклонное начертание, если оно нужно.

`none`

: Синтез отсутствующего наклонного начертания запрещён.

`oblique-only`

: То же, что `auto`, но синтез не выполняется, если задано `font-style: italic`.

## Спецификации

-   [CSS Fonts Module Level 4](https://drafts.csswg.org/css-fonts/#font-synthesis-style)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.font-synthesis-style"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p class="english">
    	Это <em>наклонное начертание</em> и
    	<strong>полужирное начертание</strong> по умолчанию.
    </p>

    <p class="english no-syn">
    	Здесь синтез <em>наклонного начертания</em> выключен, а
    	<strong>полужирное начертание</strong> остаётся.
    </p>
    ```

=== "CSS"

    ```css
    @import "https://fonts.googleapis.com/css2?family=Montserrat&display=swap";

    .english {
    	font-family: "Montserrat", sans-serif;
    }

    .no-syn {
    	font-synthesis-style: none;
    }
    ```

## Ссылки

-   Свойство [`font-synthesis-style`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/font-synthesis-style) <sup><small>MDN</small></sup>
-   [`font-synthesis`](font-synthesis.md)
-   [`font-synthesis-small-caps`](font-synthesis-small-caps.md)
-   [`font-synthesis-weight`](font-synthesis-weight.md)
-   [`font-style`](font-style.md)
