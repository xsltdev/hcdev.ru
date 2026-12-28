---
description: Функция asin() возвращает арксинус числа от −1 до 1 в виде угла от −90deg до 90deg.
---

# asin()

Функция **`asin()`** — тригонометрическая функция, которая возвращает арксинус числа от `-1` до `1`. Результат — угол от `-90deg` до `90deg`.

## Синтаксис

```css
/* Одно значение <number> */
transform: rotate(asin(-0.2));
transform: rotate(asin(2 * 0.125));

/* Другие значения */
transform: rotate(asin(pi / 5));
transform: rotate(asin(e / 3));
```

### Значения

Функция `asin(number)` принимает один параметр.

`number`

: Вычисление, которое даёт `<number>` от `-1` до `1`.

### Возвращаемое значение

Арксинус `number` всегда даёт угол от `-90deg` до `90deg`.

-   Если `number` меньше `-1` или больше `1`, результат равен `NaN`.
-   Если `number` равен `0⁻`, результат равен `0⁻`.

## Спецификации

-   [CSS Values and Units Module Level 4](https://drafts.csswg.org/css-values/#trig-funcs)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.asin"></bndby-browser-compat>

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
    	transform: rotate(asin(1));
    }

    div.box-2 {
    	transform: rotate(asin(0.5));
    }

    div.box-3 {
    	transform: rotate(asin(0));
    }

    div.box-4 {
    	transform: rotate(asin(-0.5));
    }

    div.box-5 {
    	transform: rotate(asin(-1));
    }
    ```

Поскольку `asin()` возвращает угол, результат можно сразу передать в `rotate()`.

## Ссылки

-   Функция [`asin()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/asin) <sup><small>MDN</small></sup>
-   [`sin()`](sin.md)
-   [`cos()`](cos.md)
-   [`tan()`](tan.md)
-   [`acos()`](acos.md)
-   [`atan()`](atan.md)
-   [`atan2()`](atan2.md)
