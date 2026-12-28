---
description: Свойство font-synthesis-position разрешает или запрещает браузеру синтезировать надстрочное и подстрочное начертание, если его нет в семействе шрифта.
---

# font-synthesis-position

Свойство **`font-synthesis-position`** указывает, может ли браузер синтезировать надстрочное и подстрочное начертание, если его нет в семействе шрифта, когда позиции задаются через [`font-variant-position`](font-variant-position.md). Свойство экспериментальное.

Свойство не действует при использовании элементов [`<sup>`](../html/sup.md) и [`<sub>`](../html/sub.md).

Часто удобнее управлять всеми видами синтеза через сокращение [`font-synthesis`](font-synthesis.md).

## Синтаксис

```css
/* Ключевые слова */
font-synthesis-position: auto;
font-synthesis-position: none;

/* Общие значения */
font-synthesis-position: inherit;
font-synthesis-position: initial;
font-synthesis-position: revert;
font-synthesis-position: revert-layer;
font-synthesis-position: unset;
```

### Значения

`auto`

: Браузер может синтезировать отсутствующее позиционное начертание, если оно нужно.

`none`

: Синтез отсутствующего позиционного начертания запрещён.

## Спецификации

-   [CSS Fonts Module Level 4](https://drafts.csswg.org/css-fonts/#font-synthesis-position)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.font-synthesis-position"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p>
    	Это начертания по умолчанию: <span class="super">надстрочное</span>,
    	<span class="sub">подстрочное</span>, <strong>полужирное</strong> и
    	<em>наклонное</em>.
    </p>

    <p class="no-syn">
    	Здесь синтез <span class="super">надстрочного</span> и
    	<span class="sub">подстрочного</span> начертания выключен, а
    	<strong>полужирное</strong> и <em>наклонное</em> остаются.
    </p>
    ```

=== "CSS"

    ```css
    @import "https://fonts.googleapis.com/css2?family=Montserrat&display=swap";

    * {
    	font-family: "Montserrat", sans-serif;
    }
    .super {
    	font-variant-position: super;
    }
    .sub {
    	font-variant-position: sub;
    }
    .no-syn {
    	font-synthesis-position: none;
    }
    ```

## Ссылки

-   Свойство [`font-synthesis-position`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/font-synthesis-position) <sup><small>MDN</small></sup>
-   [`font-synthesis`](font-synthesis.md)
-   [`font-synthesis-style`](font-synthesis-style.md)
-   [`font-synthesis-weight`](font-synthesis-weight.md)
-   [`font-variant-position`](font-variant-position.md)
