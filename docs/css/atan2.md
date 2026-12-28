---
description: Функция atan2() возвращает угол между положительной осью X и лучом из начала координат к точке (x, y).
---

# atan2()

Функция **`atan2()`** — тригонометрическая функция, которая принимает два значения от `-infinity` до `infinity` и возвращает угол от `-180deg` до `180deg`. Результат не привязан к конкретной единице, например к радианам.

## Синтаксис

```css
/* Два значения <number> */
transform: rotate(atan2(3, 2));

/* Два значения <dimension> */
transform: rotate(atan2(1rem, -0.5rem));

/* Два значения <percentage> */
transform: rotate(atan2(20%, -30%));

/* Другие значения */
transform: rotate(atan2(pi, 45));
transform: rotate(atan2(e, 30));
```

### Значения

Функция `atan2(y, x)` принимает два значения через запятую. Каждое значение может быть `<number>`, `<dimension>` или `<percentage>`. Оба значения должны быть одного типа; если это `<dimension>`, единицы могут различаться, например `atan2(100px, 5vw)` допустимо.

`y`

: Координата Y точки. Вычисление, которое даёт `<number>`, `<dimension>` или `<percentage>`.

`x`

: Координата X точки. Вычисление, которое даёт `<number>`, `<dimension>` или `<percentage>`.

### Возвращаемое значение

Для двух значений `x` и `y` функция `atan2(y, x)` вычисляет угол между положительной осью X и лучом из начала координат к точке `(x, y)`.

## Спецификации

-   [CSS Values and Units Module Level 4](https://drafts.csswg.org/css-values/#trig-funcs)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.atan2"></bndby-browser-compat>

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
    	transform: rotate(atan2(3, 2));
    }

    div.box-2 {
    	transform: rotate(atan2(3%, -2%));
    }

    div.box-3 {
    	transform: rotate(atan2(-1, 0.5));
    }

    div.box-4 {
    	transform: rotate(atan2(1, 0.5));
    }

    div.box-5 {
    	transform: rotate(atan2(1rem, -0.5rem));
    }
    ```

Поскольку `atan2()` возвращает угол, результат можно сразу передать в `rotate()`.

## Ссылки

-   Функция [`atan2()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/atan2) <sup><small>MDN</small></sup>
-   [`sin()`](sin.md)
-   [`cos()`](cos.md)
-   [`tan()`](tan.md)
-   [`asin()`](asin.md)
-   [`acos()`](acos.md)
-   [`atan()`](atan.md)
