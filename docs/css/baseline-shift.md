---
description: Свойство baseline-shift смещает доминирующую базовую линию текстового элемента относительно доминирующей базовой линии родителя.
---

# baseline-shift

Свойство **`baseline-shift`** смещает доминирующую базовую линию текстового элемента относительно доминирующей базовой линии родительского текстового элемента. Смещённый элемент может стать нижним или верхним индексом. Если свойство задано, оно перекрывает SVG-атрибут `baseline-shift`.

!!!note "Примечание"

	Свойство `baseline-shift` применяется только к элементам `<textPath>` и `<tspan>`, вложенным в `<svg>`. На другие SVG-, HTML- и псевдоэлементы оно не действует.

## Синтаксис

```css
/* Значения <length-percentage> */
baseline-shift: -0.5px;
baseline-shift: 4%;

/* Ключевые слова */
baseline-shift: sub;
baseline-shift: super;

/* Общие значения */
baseline-shift: inherit;
baseline-shift: initial;
baseline-shift: revert;
baseline-shift: revert-layer;
baseline-shift: unset;
```

### Значения

`sub`

: Доминирующая базовая линия смещается в положение по умолчанию для нижнего индекса.

`super`

: Доминирующая базовая линия смещается в положение по умолчанию для верхнего индекса.

`<length-percentage>`

: Поднимает (положительное значение) или опускает (отрицательное значение) доминирующую базовую линию на указанную длину или процент. Процент считается относительно `line-height` доминирующей базовой линии родительского текстового элемента.

## Спецификации

-   [CSS Inline Layout Module Level 3](https://drafts.csswg.org/css-inline/#baseline-shift-property)
-   [Scalable Vector Graphics (SVG) 2](https://w3c.github.io/svgwg/svg2-draft/text.html#BaselineShiftProperty)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.baseline-shift"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg viewBox="0 0 500 120" xmlns="http://www.w3.org/2000/svg">
    	<text x="10" y="50">
    		Ceci
    		<tspan baseline-shift="super">n'est pas</tspan>
    		une pipe super!
    	</text>
    	<text x="10" y="90">
    		Ceci
    		<tspan baseline-shift="sub">n'est pas</tspan>
    		une pipe sub!
    	</text>
    </svg>
    ```

=== "CSS"

    ```css
    text {
    	font-family: cursive;
    	font-size: 2rem;
    }
    [baseline-shift="sub"] {
    	fill: deeppink;
    }
    [baseline-shift="super"] {
    	fill: rebeccapurple;
    }

    tspan {
    	baseline-shift: sub;
    }
    ```

CSS-свойство `baseline-shift` перекрывает одноимённый SVG-атрибут, поэтому оба фрагмента `<tspan>` опускаются как нижний индекс.

## Ссылки

-   Свойство [`baseline-shift`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/baseline-shift) <sup><small>MDN</small></sup>
-   [`alignment-baseline`](alignment-baseline.md)
-   [`clip-rule`](clip-rule.md)
