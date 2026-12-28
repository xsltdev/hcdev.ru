---
description: Функция acos() возвращает арккосинус числа от −1 до 1 в виде угла от 0deg до 180deg.
---

# acos()

Функция **`acos()`** — тригонометрическая функция, которая возвращает арккосинус числа от `-1` до `1`. Результат — угол от `0deg` до `180deg`.

## Синтаксис

```css
/* Одно значение <number> */
transform: rotate(acos(-0.2));
transform: rotate(acos(2 * 0.125));

/* Другие значения */
transform: rotate(acos(pi / 5));
transform: rotate(acos(e / 3));
```

### Значения

Функция `acos(number)` принимает один параметр.

`number`

: Вычисление, которое даёт `<number>` от `-1` до `1`.

### Возвращаемое значение

Арккосинус `number` всегда даёт угол от `0deg` до `180deg`.

-   Если `number` меньше `-1` или больше `1`, результат равен `NaN`.
-   Если `number` точно равен `1`, результат равен `0`.

## Спецификации

-   [CSS Values and Units Module Level 4](https://drafts.csswg.org/css-values/#trig-funcs)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.acos"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="box box-1"></div>
    <div class="box box-2"></div>
    <div class="box box-3"></div>
    <div class="box box-4"></div>
    <div class="box box-5"></div>
    ```

=== "CSS"

    ```css
    body {
    	display: flex;
    	justify-content: center;
    	align-items: center;
    	gap: 50px;
    	min-height: 100vh;
    }

    div.box {
    	width: 100px;
    	height: 100px;
    	background: linear-gradient(orange, red);
    }

    div.box-1 {
    	transform: rotate(acos(1));
    }

    div.box-2 {
    	transform: rotate(acos(0.5));
    }

    div.box-3 {
    	transform: rotate(acos(0));
    }

    div.box-4 {
    	transform: rotate(acos(-0.5));
    }

    div.box-5 {
    	transform: rotate(acos(-1));
    }
    ```

Поскольку `acos()` возвращает угол, результат можно сразу передать в `rotate()`.

## Ссылки

-   Функция [`acos()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/acos) <sup><small>MDN</small></sup>
-   [`sin()`](sin.md)
-   [`cos()`](cos.md)
-   [`tan()`](tan.md)
-   [`asin()`](asin.md)
-   [`atan()`](atan.md)
-   [`atan2()`](atan2.md)
