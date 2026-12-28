---
description: Свойство font-synthesis-weight разрешает или запрещает браузеру синтезировать полужирное начертание, если его нет в семействе шрифта.
---

# font-synthesis-weight

Свойство **`font-synthesis-weight`** указывает, может ли браузер синтезировать полужирное начертание, если его нет в семействе шрифта.

Часто удобнее управлять всеми видами синтеза через сокращение [`font-synthesis`](font-synthesis.md).

## Синтаксис

```css
/* Ключевые слова */
font-synthesis-weight: auto;
font-synthesis-weight: none;

/* Общие значения */
font-synthesis-weight: inherit;
font-synthesis-weight: initial;
font-synthesis-weight: revert;
font-synthesis-weight: revert-layer;
font-synthesis-weight: unset;
```

### Значения

`auto`

: Браузер может синтезировать отсутствующее полужирное начертание, если оно нужно.

`none`

: Синтез отсутствующего полужирного начертания запрещён.

## Спецификации

-   [CSS Fonts Module Level 4](https://drafts.csswg.org/css-fonts/#font-synthesis-weight)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.font-synthesis-weight"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p class="english">
    	Это <strong>полужирное начертание</strong> и
    	<em>наклонное начертание</em> по умолчанию.
    </p>

    <p class="english no-syn">
    	Здесь синтез <strong>полужирного начертания</strong> выключен, а
    	<em>наклонное начертание</em> остаётся.
    </p>
    ```

=== "CSS"

    ```css
    @import "https://fonts.googleapis.com/css2?family=Montserrat&display=swap";

    .english {
    	font-family: "Montserrat", sans-serif;
    }
    .no-syn {
    	font-synthesis-weight: none;
    }
    ```

## Ссылки

-   Свойство [`font-synthesis-weight`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/font-synthesis-weight) <sup><small>MDN</small></sup>
-   [`font-synthesis`](font-synthesis.md)
-   [`font-synthesis-small-caps`](font-synthesis-small-caps.md)
-   [`font-synthesis-style`](font-synthesis-style.md)
-   [`font-weight`](font-weight.md)
