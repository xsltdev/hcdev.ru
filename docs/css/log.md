---
description: Функция log() возвращает логарифм числа. По умолчанию используется натуральный логарифм с основанием e.
---

# log()

Функция **`log()`** — экспоненциальная функция, которая возвращает логарифм числа.

Логарифм — операция, обратная возведению в степень. Это показатель, в который нужно возвести фиксированное основание, чтобы получить число, переданное первым параметром.

Если передан один параметр, используется натуральный логарифм с основанием `e` (примерно `2.7182818`). Основание можно задать любым значением через необязательный второй параметр.

## Синтаксис

```css
/* Значение <number> */
width: calc(100px * log(7.389)); /* 200px */
width: calc(100px * log(8, 2)); /* 300px */
width: calc(100px * log(625, 5)); /* 400px */
```

### Значения

Функция `log(value [, base]?)` принимает два значения через запятую.

`value`

: Вычисление, которое даёт `<number>` больше или равное `0`. Это число, от которого берётся логарифм.

`base`

: Необязательный параметр. Вычисление, которое даёт `<number>` больше или равное `0`. Это основание логарифма. Если параметр не задан, используется основание `e`.

### Возвращаемое значение

Логарифм `value` по основанию `base`, если основание задано.

Натуральный логарифм (по основанию `e`) от `value`, если основание не задано.

## Спецификации

-   [CSS Values and Units Module Level 4](https://drafts.csswg.org/css-values/#exponent-funcs)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.log"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="bar" style="--value: 50">50</div>
    <div class="bar" style="--value: 100">100</div>
    <div class="bar" style="--value: 500">500</div>
    <div class="bar" style="--value: 10000">10 000</div>
    <div class="bar" style="--value: 2000000">2 000 000</div>
    ```

=== "CSS"

    ```css
    .bar {
    	width: calc(log(var(--value), 10) * 2em);
    	height: 2em;
    	background-color: tomato;
    	color: white;
    	display: flex;
    	align-items: center;
    	justify-content: center;
    	margin: 0.25em 0;
    }
    ```

Ширина каждой полосы пропорциональна значению данных на логарифмической шкале с основанием 10.

## Ссылки

-   Функция [`log()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/log) <sup><small>MDN</small></sup>
-   [`pow()`](pow.md)
-   [`sqrt()`](sqrt.md)
-   [`hypot()`](hypot.md)
-   [`exp()`](exp.md)
