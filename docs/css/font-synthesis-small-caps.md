---
description: Свойство font-synthesis-small-caps разрешает или запрещает браузеру синтезировать капитель, если её нет в семействе шрифта.
---

# font-synthesis-small-caps

Свойство **`font-synthesis-small-caps`** указывает, может ли браузер синтезировать капитель, если её нет в семействе шрифта. Глифы капители обычно повторяют форму прописных букв, но уменьшены до размера строчных.

Часто удобнее управлять всеми видами синтеза через сокращение [`font-synthesis`](font-synthesis.md).

## Синтаксис

```css
/* Ключевые слова */
font-synthesis-small-caps: auto;
font-synthesis-small-caps: none;

/* Общие значения */
font-synthesis-small-caps: inherit;
font-synthesis-small-caps: initial;
font-synthesis-small-caps: revert;
font-synthesis-small-caps: revert-layer;
font-synthesis-small-caps: unset;
```

### Значения

`auto`

: Браузер может синтезировать отсутствующую капитель, если она нужна.

`none`

: Синтез отсутствующей капители запрещён.

## Спецификации

-   [CSS Fonts Module Level 4](https://drafts.csswg.org/css-fonts/#font-synthesis-small-caps)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.font-synthesis-small-caps"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p class="english">
    	Это начертания по умолчанию: <span class="small-caps">капитель</span>,
    	<strong>полужирное</strong> и <em>наклонное</em>.
    </p>

    <p class="english no-syn">
    	Здесь синтез <span class="small-caps">капители</span> выключен, а
    	<strong>полужирное</strong> и <em>наклонное</em> остаются.
    </p>
    ```

=== "CSS"

    ```css
    @import "https://fonts.googleapis.com/css2?family=Montserrat&display=swap";

    .english {
    	font-family: "Montserrat", sans-serif;
    }
    .small-caps {
    	font-variant: small-caps;
    }
    .no-syn {
    	font-synthesis-small-caps: none;
    }
    ```

## Ссылки

-   Свойство [`font-synthesis-small-caps`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/font-synthesis-small-caps) <sup><small>MDN</small></sup>
-   [`font-synthesis`](font-synthesis.md)
-   [`font-synthesis-style`](font-synthesis-style.md)
-   [`font-synthesis-weight`](font-synthesis-weight.md)
-   [`font-variant`](font-variant.md)
-   [`font-variant-caps`](font-variant-caps.md)
