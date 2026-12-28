---
description: Функция atan() возвращает арктангенс числа от −∞ до +∞ в виде угла от −90deg до 90deg.
---

# atan()

Функция **`atan()`** — тригонометрическая функция, которая возвращает арктангенс числа от `-∞` до `+∞`. Результат — угол от `-90deg` до `90deg`.

## Синтаксис

```css
/* Одно значение <number> */
transform: rotate(atan(1));
transform: rotate(atan(4 * 50));

/* Другие значения */
transform: rotate(atan(pi / 2));
transform: rotate(atan(e * 3));
```

### Значения

Функция `atan(number)` принимает один параметр.

`number`

: Вычисление, которое даёт `<number>` от `-∞` до `+∞`.

### Возвращаемое значение

Арктангенс `number` всегда даёт угол от `-90deg` до `90deg`.

-   Если `number` равен `0⁻`, результат равен `0⁻`.
-   Если `number` равен `+∞`, результат равен `90deg`.
-   Если `number` равен `-∞`, результат равен `-90deg`.

Соответствия:

-   `atan(-infinity)` соответствует `-90deg`;
-   `atan(-1)` соответствует `-45deg`;
-   `atan(0)` соответствует `0deg`;
-   `atan(1)` соответствует `45deg`;
-   `atan(infinity)` соответствует `90deg`.

## Спецификации

-   [CSS Values and Units Module Level 4](https://drafts.csswg.org/css-values/#trig-funcs)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.atan"></bndby-browser-compat>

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
    	transform: rotate(atan(-99999));
    }

    div.box-2 {
    	transform: rotate(atan(-1));
    }

    div.box-3 {
    	transform: rotate(atan(0));
    }

    div.box-4 {
    	transform: rotate(atan(1));
    }

    div.box-5 {
    	transform: rotate(atan(99999));
    }
    ```

Поскольку `atan()` возвращает угол, результат можно сразу передать в `rotate()`.

## Ссылки

-   Функция [`atan()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/atan) <sup><small>MDN</small></sup>
-   [`sin()`](sin.md)
-   [`cos()`](cos.md)
-   [`tan()`](tan.md)
-   [`asin()`](asin.md)
-   [`acos()`](acos.md)
-   [`atan2()`](atan2.md)
