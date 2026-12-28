---
description: Свойство math-depth задаёт глубину элемента математической формулы относительно её верхнего контейнера и влияет на размер шрифта при font-size: math.
---

# math-depth

Свойство **`math-depth`** описывает глубину каждого элемента математической формулы относительно верхнего контейнера этой формулы. Глубина используется, чтобы масштабировать вычисленное значение размера шрифта, когда задано `font-size: math`.

!!!note "Примечание"

	В таблице стилей пользовательского агента MathML Core для элементов `<math>` по умолчанию задано `font-size: math`, поэтому это значение не обязательно указывать явно.

## Синтаксис

```css
/* Ключевое слово */
math-depth: auto-add;

/* Относительные значения */
math-depth: add(2);
math-depth: add(-2);

/* Абсолютное значение */
math-depth: 4;

/* Общие значения */
math-depth: inherit;
math-depth: initial;
math-depth: revert;
math-depth: revert-layer;
math-depth: unset;
```

### Значения

`auto-add`

: Задаёт унаследованное значение `math-depth` плюс `1`, если унаследованный `math-style` равен `compact`.

`add(<целое>)`

: Задаёт унаследованное значение `math-depth` плюс указанное целое число.

`<целое>`

: Задаёт указанное целое число.

## Спецификации

-   [MathML Core](https://w3c.github.io/mathml-core/#the-math-script-level-property)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.math-depth"></bndby-browser-compat>

## Пример

Числа в подформулах показывают значение `math-depth` и применённый коэффициент масштаба. Первый элемент `<mtext>` служит ориентиром и не имеет особых стилей. Вторая и третья подформулы используют `math-depth: auto-add` и показывают, как масштабирование зависит от `math-style`. Последние две подформулы задают `math-depth` явно.

=== "HTML"

    ```html
    <p>
    	<math>
    		<mtext>0</mtext>

    		<!-- auto-add не действует, когда math-style равен normal -->
    		<mrow style="math-style: normal">
    			<mrow style="math-depth: auto-add">
    				<mtext>0</mtext>
    			</mrow>
    		</mrow>

    		<!-- унаследованный math-style равен compact, поэтому math-depth становится 1 -->
    		<mrow style="math-depth: auto-add">
    			<mtext>1</mtext>
    		</mrow>

    		<mrow style="math-depth: add(2)">
    			<mtext>2</mtext>
    			<mrow style="math-depth: add(-1)">
    				<mtext>1</mtext>
    			</mrow>
    			<mrow style="math-depth: 0">
    				<mtext>0</mtext>
    			</mrow>
    		</mrow>
    	</math>
    </p>
    ```

=== "CSS"

    ```css
    p {
    	font-size: 3rem;
    	margin: 1rem 0;
    }
    ```

## Ссылки

-   Свойство [`math-depth`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/math-depth) <sup><small>MDN</small></sup>
-   [`font-size`](font-size.md)
-   [`math-style`](math-style.md)
