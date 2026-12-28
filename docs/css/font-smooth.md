---
description: Нестандартное свойство font-smooth управляет сглаживанием шрифтов при отрисовке текста.
---

# font-smooth

Свойство **`font-smooth`** управляет применением сглаживания при отрисовке шрифтов. Свойство нестандартное и не входит ни в одну спецификацию.

## Синтаксис

```css
/* Ключевые слова */
font-smooth: auto;
font-smooth: never;
font-smooth: always;

/* Значение <length> */
font-smooth: 2em;

/* Общие значения */
font-smooth: inherit;
font-smooth: initial;
font-smooth: revert;
font-smooth: revert-layer;
font-smooth: unset;
```

### Значения

`auto`

: Браузер сам выбирает режим сглаживания.

`never`

: Сглаживание не применяется.

`always`

: Сглаживание применяется всегда.

`<length>`

: Длина, которая участвует в выборе режима сглаживания.

## Описание

WebKit реализует похожее свойство **`-webkit-font-smoothing`** с другими значениями. Оно работает только в macOS:

-   `auto` — браузер решает сам; при возможности используется субпиксельное сглаживание, это значение по умолчанию;
-   `none` — сглаживание выключено, края букв остаются ступенчатыми;
-   `antialiased` — сглаживание на уровне пикселя, а не субпикселя. Для светлого текста на тёмном фоне шрифт выглядит легче;
-   `subpixel-antialiased` — на большинстве экранов без Retina даёт самый чёткий текст.

Firefox реализует похожее свойство **`-moz-osx-font-smoothing`**. Оно тоже работает только в macOS:

-   `auto` — браузер выбирает оптимизацию, обычно `grayscale`;
-   `grayscale` — оттенки серого вместо субпиксельного сглаживания. Для светлого текста на тёмном фоне шрифт выглядит легче.

## Спецификации

Свойство не входит ни в одну спецификацию.

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.font-smooth"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p>Без сглаживания шрифта</p>

    <p class="smoothed">Со сглаживанием шрифта</p>
    ```

=== "CSS"

    ```css
    html {
    	background-color: black;
    	color: white;
    	font-size: 3rem;
    }

    p {
    	text-align: center;
    }

    .smoothed {
    	-webkit-font-smoothing: antialiased;
    	-moz-osx-font-smoothing: grayscale;
    }
    ```

В Safari, Chromium и Firefox на macOS сглаженный текст обычно выглядит чуть легче по насыщенности.

## Ссылки

-   Свойство [`font-smooth`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/font-smooth) <sup><small>MDN</small></sup>
-   [`font`](font.md)
-   [`font-family`](font-family.md)
