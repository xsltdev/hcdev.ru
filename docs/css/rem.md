---
description: Функция rem() возвращает остаток от деления первого параметра на второй, сохраняя знак делимого.
---

# rem()

Функция **`rem()`** возвращает остаток от деления первого параметра на второй, подобно оператору остатка в JavaScript (`%`). Остаток — значение, которое остаётся после деления делимого на делитель. Знак результата совпадает со знаком делимого.

!!!note "Примечание"

	Единица `rem` описана на странице типа `<length>`. Эта статья посвящена функции `rem()`.

Например, `rem(27, 5)` возвращает `2`: при делении 27 на 5 получается 5 и остаток 2. Полная запись: `27 / 5 = 5 * 5 + 2`.

## Синтаксис

```css
/* Безразмерное <number> */
line-height: rem(21, 2); /* 1 */
line-height: rem(14, 5); /* 4 */
line-height: rem(5.5, 2); /* 1.5 */

/* <percentage> и <dimension> с единицами */
margin: rem(14%, 3%); /* 2% */
margin: rem(18px, 5px); /* 3px */
margin: rem(10rem, 6rem); /* 4rem */
margin: rem(26vmin, 7vmin); /* 5vmin */
margin: rem(1000px, 29rem); /* 72px, если размер шрифта корня 16px */

/* Отрицательные и положительные значения */
rotate: rem(200deg, 30deg); /* 20deg */
rotate: rem(140deg, -90deg); /* 50deg */
rotate: rem(-90deg, 20deg); /* -10deg */
rotate: rem(-55deg, -15deg); /* -10deg */

/* Вычисления */
scale: rem(10 * 2, 1.7); /* 1.3 */
rotate: rem(10turn, 18turn / 3); /* 4turn */
transition-duration: rem(20s / 2, 3000ms * 2); /* 4s */
```

### Значения

Функция `rem(dividend, divisor)` принимает два значения через запятую. Оба параметра должны быть одного типа: число, размерность или `percentage`. Единицы могут различаться, но тип размерности должен совпадать: `length`, `angle`, `time` или `frequency`.

`dividend`

: Вычисление, которое даёт `<number>`, `<dimension>` или `<percentage>` — делимое.

`divisor`

: Вычисление, которое даёт `<number>`, `<dimension>` или `<percentage>` — делитель.

### Возвращаемое значение

`<number>`, `<dimension>` или `<percentage>` того же типа, что и параметры, — остаток от деления.

-   Если `divisor` равен `0`, результат — `NaN`.
-   Если `dividend` бесконечен, результат — `NaN`.
-   Если делимое положительно, результат положителен (`0⁺`); если отрицательно — отрицателен (`0⁻`).

## Спецификации

-   [CSS Values and Units Module Level 4](https://drafts.csswg.org/css-values/#funcdef-rem)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.rem"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="box">18px</div>
    <div class="box remainder">остаток</div>
    ```

=== "CSS"

    ```css
    .box {
    	height: 40px;
    	margin: 8px 0;
    	background: lightblue;
    	font-family: sans-serif;
    }

    .remainder {
    	width: rem(18px, 5px); /* 3px */
    	background: tomato;
    }
    ```

## Ссылки

-   Функция [`rem()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/rem) <sup><small>MDN</small></sup>
-   [`round()`](round.md)
