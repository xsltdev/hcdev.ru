---
description: Свойство math-shift указывает, поднимать ли верхние индексы в формулах MathML обычным или компактным сдвигом.
---

# math-shift

Свойство **`math-shift`** указывает, поднимать ли верхние индексы внутри формул MathML обычным или компактным сдвигом.

## Синтаксис

```css
/* Ключевые слова */
math-shift: normal;
math-shift: compact;

/* Общие значения */
math-shift: inherit;
math-shift: initial;
math-shift: revert;
math-shift: revert-layer;
math-shift: unset;
```

### Значения

`normal`

: Начальное значение, обычная отрисовка. Верхние индексы в формулах MathML используют параметр `superscriptShiftUp` из таблицы OpenType MATH.

`compact`

: Компактная отрисовка. Верхние индексы в формулах MathML используют параметр `superscriptShiftUpCramped` из таблицы OpenType MATH, который обычно меньше.

## Спецификации

-   [MathML Core](https://w3c.github.io/mathml-core/#the-math-shift)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.math-shift"></bndby-browser-compat>

## Пример

Ниже показаны две записи «x в квадрате» шрифтом с таблицей OpenType MATH. Свойство `math-shift` поднимает индексы обычным и компактным сдвигом. У второй двойки сдвиг компактнее, то есть индекс расположен ниже.

=== "HTML"

    ```html
    <math>
    	<msup>
    		<mi>x</mi>
    		<mn>2</mn>
    	</msup>
    	<msup class="compact-shift">
    		<mi>x</mi>
    		<mn>2</mn>
    	</msup>
    </math>
    ```

=== "CSS"

    ```css
    math {
    	font-size: 64pt;
    	math-shift: normal;
    }

    .compact-shift {
    	math-shift: compact;
    }
    ```

## Ссылки

-   Свойство [`math-shift`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/math-shift) <sup><small>MDN</small></sup>
-   [`math-depth`](math-depth.md)
-   [`font-size`](font-size.md)
