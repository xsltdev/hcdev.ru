---
description: Функция matrix3d() задаёт трёхмерное преобразование однородной матрицей 4×4.
---

# matrix3d()

Функция **`matrix3d()`** задаёт трёхмерное преобразование однородной матрицей 4×4. Результат имеет тип `<transform-function>`.

## Синтаксис

```css
matrix3d(a1, b1, c1, d1, a2, b2, c2, d2, a3, b3, c3, d3, a4, b4, c4, d4);
```

### Значения

Функция задаётся 16 значениями в порядке столбцов.

`a1` `b1` `c1` `d1` `a2` `b2` `c2` `d2` `a3` `b3` `c3` `d3`

: Числа `<number>`, описывающие линейное преобразование.

`a4` `b4` `c4` `d4`

: Числа `<number>`, описывающие перенос.

## Спецификации

-   [CSS Transforms Module Level 2](https://drafts.csswg.org/css-transforms-2/#funcdef-matrix3d)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.transform-function.matrix3d"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="foo">
    	Текст, к которому применяется комбинированный перенос и масштаб.
    </div>
    ```

=== "CSS"

    ```css
    .foo {
    	width: 50%;
    	padding: 1em;
    	color: white;
    	background: #ff8c66;
    	border: 2px dashed black;
    	text-align: center;
    	animation: MotionScale 2s alternate linear infinite;
    }

    @keyframes MotionScale {
    	0% {
    		transform: matrix3d(
    			1, 0, 0, 0,
    			0, 1, 0, 0,
    			0, 0, 1, 0,
    			-50, -100, 0, 1.1
    		);
    	}

    	50% {
    		transform: matrix3d(
    			1, 0, 0, 0,
    			0, 1, 0, 0,
    			0, 0, 1, 0,
    			0, 0, 0, 0.9
    		);
    	}

    	100% {
    		transform: matrix3d(
    			1, 0, 0, 0,
    			0, 1, 0, 0,
    			0, 0, 1, 0,
    			50, 100, 0, 1.1
    		);
    	}
    }
    ```

Матрица одновременно переносит элемент и меняет масштаб.

## Ссылки

-   Функция [`matrix3d()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/transform-function/matrix3d) <sup><small>MDN</small></sup>
-   [`matrix()`](matrix.md)
-   [`transform`](transform.md)
-   [`translate`](translate.md)
-   [`scale`](scale.md)
-   [`rotate`](rotate.md)
