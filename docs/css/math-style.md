---
description: Свойство math-style указывает, отрисовывать ли уравнения MathML с обычной или компактной высотой.
---

# math-style

Свойство **`math-style`** указывает, отрисовывать ли уравнения MathML с обычной или компактной высотой.

## Синтаксис

```css
/* Ключевые слова */
math-style: normal;
math-style: compact;

/* Общие значения */
math-style: inherit;
math-style: initial;
math-style: revert;
math-style: revert-layer;
math-style: unset;
```

### Значения

`normal`

: Начальное значение, обычная отрисовка.

`compact`

: Макет формулы у потомков старается уменьшить логическую высоту.

## Спецификации

-   [MathML Core](https://w3c.github.io/mathml-core/#the-math-style-property)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.math-style"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p>
    	Обычная высота
    	<math>
    		<mrow>
    			<munderover>
    				<mo>∑</mo>
    				<mrow>
    					<mi>n</mi>
    					<mo>=</mo>
    					<mn>1</mn>
    				</mrow>
    				<mrow>
    					<mo>+</mo>
    					<mn>∞</mn>
    				</mrow>
    			</munderover>
    		</mrow>
    	</math>
    	и компактная высота
    	<math class="compact">
    		<mrow>
    			<munderover>
    				<mo>∑</mo>
    				<mrow>
    					<mi>n</mi>
    					<mo>=</mo>
    					<mn>1</mn>
    				</mrow>
    				<mrow>
    					<mo>+</mo>
    					<mn>∞</mn>
    				</mrow>
    			</munderover>
    		</mrow>
    	</math>
    	уравнений.
    </p>
    ```

=== "CSS"

    ```css
    math {
    	math-style: normal;
    }

    .compact {
    	math-style: compact;
    }
    ```

## Ссылки

-   Свойство [`math-style`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/math-style) <sup><small>MDN</small></sup>
-   [`math-depth`](math-depth.md)
-   [`font-size`](font-size.md)
