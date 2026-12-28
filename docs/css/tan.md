---
description: Функция tan() возвращает тангенс числа или угла — значение от −∞ до +∞.
---

# tan()

Функция **`tan()`** — тригонометрическая функция, которая возвращает тангенс числа, то есть значение от `−infinity` до `infinity`. Функция принимает одно вычисление, которое должно дать `<number>` или угол. Безразмерное число трактуется как радианы.

## Синтаксис

```css
/* Одно значение <angle> */
width: calc(100px * tan(45deg));
width: calc(100px * tan(0.125turn));
width: calc(100px * tan(0.785398163rad));

/* Одно значение <number> */
width: calc(100px * tan(0.5773502));
width: calc(100px * tan(1.732 - 1));

/* Другие значения */
width: calc(100px * tan(pi / 3));
width: calc(100px * tan(e));
```

### Значения

Функция `tan(angle)` принимает один параметр.

`angle`

: Вычисление, которое даёт `<number>` или угол. Безразмерные числа трактуются как радианы.

### Возвращаемое значение

Тангенс угла всегда даёт число от `−∞` до `+∞`.

-   Если `angle` равен `infinity`, `-infinity` или `NaN`, результат — `NaN`.
-   Если `angle` равен `0⁻`, результат — `0⁻`.
-   Если `angle` совпадает с асимптотой, например `90deg` или `270deg`, результат явно не определён. Не следует полагаться на какое-либо конкретное значение `tan()` для таких входных данных.

## Спецификации

-   [CSS Values and Units Module Level 4](https://drafts.csswg.org/css-values/#trig-funcs)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.tan"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="parallelogram"></div>
    ```

=== "CSS"

    ```css
    .parallelogram {
    	--w: 400;
    	--h: 200;
    	--angle: 30deg;
    	position: relative;
    	width: calc(1px * var(--w));
    	height: calc(1px * var(--h));
    }

    .parallelogram::before {
    	content: "";
    	position: absolute;
    	width: calc(100% - 100% * var(--h) / var(--w) * tan(var(--angle)));
    	height: 100%;
    	transform-origin: 0 100%;
    	transform: skewX(calc(0deg - var(--angle)));
    	background-color: red;
    }
    ```

Функцию `tan()` можно использовать, чтобы нарисовать параллелограмм с заданной ограничивающей рамкой.

## Ссылки

-   Функция [`tan()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/tan) <sup><small>MDN</small></sup>
-   [`sin()`](sin.md)
-   [`cos()`](cos.md)
-   [`asin()`](asin.md)
-   [`acos()`](acos.md)
-   [`atan()`](atan.md)
-   [`atan2()`](atan2.md)
