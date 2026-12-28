---
description: Свойство alignment-baseline задаёт базовую линию, по которой выравниваются текст и строчное содержимое блока.
---

# alignment-baseline

Свойство **`alignment-baseline`** задаёт базовую линию, по которой выравниваются текст и строчное содержимое блока. Выравнивание по базовой линии описывает соотношение базовых линий нескольких объектов внутри общего контекста выравнивания.

!!!note "Примечание"

	Свойство `alignment-baseline` действует только на строчные блоки, flex-элементы, grid-элементы, ячейки таблицы и SVG-элементы `<text>`, `<textPath>` и `<tspan>`. Если свойство задано, оно перекрывает SVG-атрибут `alignment-baseline`.

В строчном контексте форматирования фрагменты строчных блоков и глифы разделяют контекст выравнивания, который задаёт родительский строчный фрагмент вдоль своей строчной оси. В SVG-тексте те же значения указывают базовую линию, которая совмещается с текущей позицией текста.

## Синтаксис

```css
/* Начальное значение */
alignment-baseline: baseline;

/* Ключевые слова */
alignment-baseline: alphabetic;
alignment-baseline: central;
alignment-baseline: ideographic;
alignment-baseline: mathematical;
alignment-baseline: middle;
alignment-baseline: text-bottom;
alignment-baseline: text-top;

/* Сопоставляемые значения */
alignment-baseline: text-before-edge; /* text-top */
alignment-baseline: text-after-edge; /* text-bottom */

/* Устаревшие значения */
alignment-baseline: auto;
alignment-baseline: before-edge;
alignment-baseline: after-edge;
alignment-baseline: hanging;

/* Общие значения */
alignment-baseline: inherit;
alignment-baseline: initial;
alignment-baseline: revert;
alignment-baseline: revert-layer;
alignment-baseline: unset;
```

### Значения

`baseline`

: Используется значение `dominant-baseline` родителя.

`alphabetic`

: Применяется для латиницы, кириллицы, греческого и многих других письменностей. Совмещает алфавитную базовую линию блока с базовой линией родителя. Эта линия соответствует нижней границе большинства, но не всех символов.

`central`

: Совмещает центральную базовую линию блока с центральной базовой линией родителя. Она соответствует идеографической центральной линии посередине между идеографическими линиями `under` и `over`.

`ideographic`

: Совмещает идеографическую базовую линию нижней стороны символа с базовой линией родителя. Таблица базовых линий строится по идеографической таблице шрифта.

`mathematical`

: Совмещает математическую базовую линию блока с базовой линией родителя. Это центральная линия, вокруг которой проектируются математические символы.

`middle`

: Совмещает вертикальную середину блока с базовой линией родителя плюс половина x-высоты родителя. Используются x-middle базовые линии. При `text-orientation: upright`, когда алфавитная линия и x-высота фактически теряют смысл, вместо них используется базовая линия `central`.

`text-bottom`

: Совмещает низ блока с верхом области содержимого родителя, используя край line-under строчного блока содержимого.

`text-top`

: Совмещает верх блока с верхом области содержимого родителя, используя край line-over строчного блока содержимого.

!!!note "Примечание"

	В SVG2 значения `auto`, `before-edge` и `after-edge` объявлены устаревшими. Ключевое слово `text-before-edge` является псевдонимом `text-top`, а `text-after-edge` — псевдонимом `text-bottom`. Эти ключевые слова не следует использовать как часть сокращения [`vertical-align`](vertical-align.md). Браузеры поддерживают `auto` как синоним `baseline` и значение `hanging`, при котором точка выравнивания объекта совмещается с «висячей» базовой линией родительского текстового элемента, но оба значения не входят в спецификацию.

## Спецификации

-   [CSS Inline Layout Module Level 3](https://drafts.csswg.org/css-inline/#alignment-baseline-property)
-   [Scalable Vector Graphics (SVG) 2](https://w3c.github.io/svgwg/svg2-draft/text.html#AlignmentBaselineProperty)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.alignment-baseline"></bndby-browser-compat>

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
    	<text x="0" y="20" fill="red">baseline</text>
    	<text x="0" y="60" fill="red">baseline</text>
    	<text x="0" y="100" fill="red">baseline</text>
    	<text x="0" y="140" fill="red">baseline</text>
    </svg>
    ```

=== "CSS"

    ```css
    text {
    	font-size: 20px;
    	alignment-baseline: baseline;
    }
    text:nth-of-type(1) {
    	alignment-baseline: alphabetic;
    }
    text:nth-of-type(2) {
    	alignment-baseline: central;
    }
    text:nth-of-type(3) {
    	alignment-baseline: hanging;
    }
    text:nth-of-type(4) {
    	alignment-baseline: ideographic;
    }
    text:nth-of-type(5) {
    	alignment-baseline: mathematical;
    }
    text:nth-of-type(6) {
    	alignment-baseline: middle;
    }
    text:nth-of-type(7) {
    	alignment-baseline: text-bottom;
    }
    text:nth-of-type(8) {
    	alignment-baseline: text-top;
    }
    ```

## Ссылки

-   Свойство [`alignment-baseline`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/alignment-baseline) <sup><small>MDN</small></sup>
-   [`vertical-align`](vertical-align.md)
