---
description: Функция hypot() возвращает квадратный корень из суммы квадратов своих параметров.
---

# hypot()

Функция **`hypot()`** — экспоненциальная функция, которая возвращает квадратный корень из суммы квадратов своих параметров.

В отличие от `pow()` и `sqrt()`, которые работают только с числами без единиц, `hypot()` принимает значения с единицами, но все аргументы должны быть одного типа.

## Синтаксис

```css
/* Значение <number> */
width: hypot(2em); /* 2em */
width: hypot(3em, 4em); /* 5em */
width: hypot(30px, 40px); /* 50px */
width: hypot(48px, 64px); /* 80px */
width: hypot(3px, 4px, 5px); /* 7.0710678118654755px */
```

### Значения

Функция `hypot(x [, ...]#)` принимает одно или несколько вычислений через запятую.

`x`, `x2`, ..., `xN`

: Вычисление, которое даёт `<number>`, `<dimension>` или `<percentage>`.

### Возвращаемое значение

`<number>`, `<dimension>` или `<percentage>` (в зависимости от входных значений) — квадратный корень из суммы квадратов параметров.

-   Если любой из аргументов равен бесконечности, результат равен `+∞`.
-   Если передан один параметр, результат равен его абсолютному значению. `hypot(2em)` и `hypot(-2em)` оба дают `2em`.

## Спецификации

-   [CSS Values and Units Module Level 4](https://drafts.csswg.org/css-values/#exponent-funcs)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.hypot"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="boxes">
    	<div class="box">100px</div>
    	<div class="box one">100px</div>
    	<div class="box two">141.42px</div>
    	<div class="box three">250px</div>
    </div>
    ```

=== "CSS"

    ```css
    :root {
    	--size-0: 100px;
    	--size-1: hypot(var(--size-0)); /* 100px */
    	--size-2: hypot(var(--size-0), var(--size-0)); /* 141.42px */
    	--size-3: hypot(
    		calc(var(--size-0) * 1.5),
    		calc(var(--size-0) * 2)
    	); /* 250px */
    }

    .boxes {
    	display: flex;
    	flex-wrap: wrap;
    	justify-content: space-around;
    }

    .box {
    	width: var(--size-0);
    	height: var(--size-0);
    	background-color: tomato;
    	color: white;
    	display: flex;
    	align-items: center;
    	justify-content: center;
    }

    .one {
    	width: var(--size-1);
    	height: var(--size-1);
    }

    .two {
    	width: var(--size-2);
    	height: var(--size-2);
    }

    .three {
    	width: var(--size-3);
    	height: var(--size-3);
    }
    ```

Размеры блоков вычисляются через `hypot()`: один аргумент даёт абсолютное значение, два одинаковых аргумента дают диагональ квадрата, а `hypot(150px, 200px)` даёт `250px`.

## Ссылки

-   Функция [`hypot()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/hypot) <sup><small>MDN</small></sup>
-   [`pow()`](pow.md)
-   [`sqrt()`](sqrt.md)
-   [`log()`](log.md)
-   [`exp()`](exp.md)
