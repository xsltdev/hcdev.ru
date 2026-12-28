---
description: Функция matrix() задаёт однородную двумерную матрицу преобразования.
---

# matrix()

Функция **`matrix()`** задаёт однородную двумерную матрицу преобразования. Результат имеет тип `<transform-function>`.

!!!note "Примечание"

	Функция `matrix(a, b, c, d, tx, ty)` — сокращение для `matrix3d(a, b, 0, 0, c, d, 0, 0, 0, 0, 1, 0, tx, ty, 0, 1)`.

## Синтаксис

```css
matrix(a, b, c, d, tx, ty);
```

### Значения

Функция задаётся шестью значениями в порядке столбцов. Постоянные значения подразумеваются и не передаются.

`a` `b` `c` `d`

: Числа `<number>`, описывающие линейное преобразование.

`tx` `ty`

: Числа `<number>`, описывающие перенос.

Значения соответствуют функциям `matrix(scaleX(), skewY(), skewX(), scaleY(), translateX(), translateY())`.

## Спецификации

-   [CSS Transforms Module Level 1](https://drafts.csswg.org/css-transforms/#funcdef-transform-matrix)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.transform-function.matrix"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div>Обычный</div>
    <div class="changed">Изменённый</div>
    ```

=== "CSS"

    ```css
    div {
    	width: 80px;
    	height: 80px;
    	background-color: skyblue;
    }

    .changed {
    	transform: matrix(1, 2, -1, 1, 80, 80);
    	background-color: pink;
    }
    ```

Второй блок сдвигается и искажается матрицей `matrix(1, 2, -1, 1, 80, 80)`.

## Ссылки

-   Функция [`matrix()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/transform-function/matrix) <sup><small>MDN</small></sup>
-   [`matrix3d()`](matrix3d.md)
-   [`transform`](transform.md)
-   [`translate`](translate.md)
-   [`scale`](scale.md)
-   [`rotate`](rotate.md)
