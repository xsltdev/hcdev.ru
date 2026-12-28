---
description: Функция sqrt() возвращает квадратный корень числа.
---

# sqrt()

Функция **`sqrt()`** — показательная функция, которая возвращает квадратный корень числа.

Запись `pow(x, 0.5)` эквивалентна `sqrt(x)`.

## Синтаксис

```css
/* Значение <number> */
width: calc(100px * sqrt(9)); /* 300px */
width: calc(100px * sqrt(25)); /* 500px */
width: calc(100px * sqrt(100)); /* 1000px */
```

### Значения

Функция `sqrt(x)` принимает один параметр.

`x`

: Вычисление, которое даёт `<number>` больше или равное `0`.

### Возвращаемое значение

Возвращает `<number>` — квадратный корень `x`.

-   Если `x` равен `+∞`, результат — `+∞`.
-   Если `x` равен `0⁻`, результат — `0⁻`.
-   Если `x` меньше `0`, результат — `NaN`.

## Спецификации

-   [CSS Values and Units Module Level 4](https://drafts.csswg.org/css-values/#exponent-funcs)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.sqrt"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="boxes">
    	<div class="box">50px</div>
    	<div class="box one">100px</div>
    	<div class="box two">150px</div>
    	<div class="box three">200px</div>
    </div>
    ```

=== "CSS"

    ```css
    :root {
    	--size-0: 50px;
    	--size-1: calc(var(--size-0) * sqrt(4)); /* 100px */
    	--size-2: calc(var(--size-0) * sqrt(9)); /* 150px */
    	--size-3: calc(var(--size-0) * sqrt(16)); /* 200px */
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

Размеры задаются через пользовательские свойства. `--size-1` получается умножением `--size-0` на квадратный корень из `4`, то есть на `2`. Аналогично `--size-2` и `--size-3` дают `150px` и `200px`.

## Ссылки

-   Функция [`sqrt()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/sqrt) <sup><small>MDN</small></sup>
-   [`pow()`](pow.md)
-   [`hypot()`](hypot.md)
-   [`log()`](log.md)
-   [`exp()`](exp.md)
