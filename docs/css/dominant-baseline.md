---
description: Свойство dominant-baseline выбирает базовую линию для выравнивания текста и строчного содержимого блока.
---

# dominant-baseline

Свойство **`dominant-baseline`** задаёт базовую линию, по которой выравниваются текст и строчное содержимое блока. Оно также указывает базовую линию по умолчанию для блоков, которые участвуют в выравнивании по базовой линии в контексте этого блока. Если свойство задано, оно перекрывает атрибут `dominant-baseline`.

Базовые линии берутся из таблицы базовых линий шрифта. Если в номинальном шрифте нет такой таблицы или в ней нет нужной записи, браузер может определить положение базовой линии эвристически.

!!!note "Примечание"

	Свойство `dominant-baseline` действует только на SVG-элементы `<text>`, `<textPath>` и `<tspan>`.

## Синтаксис

```css
/* Начальное значение */
dominant-baseline: auto;

/* Ключевые слова */
dominant-baseline: alphabetic;
dominant-baseline: central;
dominant-baseline: hanging;
dominant-baseline: ideographic;
dominant-baseline: mathematical;
dominant-baseline: middle;
dominant-baseline: text-bottom;
dominant-baseline: text-top;

/* Общие значения */
dominant-baseline: inherit;
dominant-baseline: initial;
dominant-baseline: revert;
dominant-baseline: revert-layer;
dominant-baseline: unset;
```

### Значения

`auto`

: Если свойство применено к `<text>`, вычисленное значение зависит от `writing-mode`. При горизонтальном режиме используется `alphabetic`, при вертикальном — `central`. Для `<tspan>` и `<textPath>` базовая линия и таблица остаются такими же, как у родительского текстового элемента.

`alphabetic`

: Идентификатор доминирующей базовой линии — `alphabetic`. Таблица строится по алфавитной таблице шрифта, а размер шрифта таблицы берётся из `font-size` элемента.

`central`

: Идентификатор — `central`. Таблица строится по определённым базовым линиям шрифта в порядке приоритета: `ideographic`, `alphabetic`, `hanging`, `mathematical`.

`hanging`

: Идентификатор — `hanging`. Таблица строится по висячей таблице шрифта.

`ideographic`

: Идентификатор — `ideographic`. Таблица строится по идеографической таблице шрифта.

`mathematical`

: Идентификатор — `mathematical`. Таблица строится по математической таблице шрифта.

`middle`

: Идентификатор — `middle`. Таблица выбирается в том же порядке приоритета, что и для `central`.

`text-bottom`

: В качестве базовой линии используется край *line-under*, обычно нижний край em-бокса шрифта.

`text-top`

: В качестве базовой линии используется край *line-over*, обычно верхний край em-бокса шрифта.

## Спецификации

-   [CSS Inline Layout Module Level 3](https://drafts.csswg.org/css-inline/#dominant-baseline-property)
-   [Scalable Vector Graphics (SVG) 2](https://w3c.github.io/svgwg/svg2-draft/text.html#DominantBaselineProperty)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.dominant-baseline"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg viewBox="0 0 450 160" width="700" height="200">
    	<text x="50" y="20">alphabetic</text>
    	<text x="50" y="60">central</text>
    	<text x="50" y="100">hanging</text>
    	<text x="50" y="140">ideographic</text>
    	<text x="250" y="20">mathematical</text>
    	<text x="250" y="60">middle</text>
    	<text x="250" y="100">text-bottom</text>
    	<text x="250" y="140">text-top</text>
    	<path
    		d="M   0,20 l 400,0
    		   m -400,40 l 400,0
    		   m -400,40 l 400,0
    		   m -400,40 l 400,0"
    		stroke="grey" />
    	<text x="0" y="20" fill="red">auto</text>
    	<text x="0" y="60" fill="red">auto</text>
    	<text x="0" y="100" fill="red">auto</text>
    	<text x="0" y="140" fill="red">auto</text>
    </svg>
    ```

=== "CSS"

    ```css
    text {
    	font-size: 20px;
    }
    text:nth-of-type(1) {
    	dominant-baseline: alphabetic;
    }
    text:nth-of-type(2) {
    	dominant-baseline: central;
    }
    text:nth-of-type(3) {
    	dominant-baseline: hanging;
    }
    text:nth-of-type(4) {
    	dominant-baseline: ideographic;
    }
    text:nth-of-type(5) {
    	dominant-baseline: mathematical;
    }
    text:nth-of-type(6) {
    	dominant-baseline: middle;
    }
    text:nth-of-type(7) {
    	dominant-baseline: text-bottom;
    }
    text:nth-of-type(8) {
    	dominant-baseline: text-top;
    }
    ```

## Ссылки

-   Свойство [`dominant-baseline`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/dominant-baseline) <sup><small>MDN</small></sup>
-   [`vertical-align`](vertical-align.md)
-   [`writing-mode`](writing-mode.md)
