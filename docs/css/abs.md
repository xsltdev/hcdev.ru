---
description: Функция abs() возвращает абсолютное значение аргумента того же типа, что и входное значение.
---

# abs()

Функция **`abs()`** возвращает абсолютное значение аргумента. Тип результата совпадает с типом входного значения.

## Синтаксис

```css
/* abs( <calc-sum> ) */
abs(20% - 100px);
abs(var(--gradientAngle));
```

### Значения

Функция `abs()` принимает один параметр.

`<calc-sum>`

: Выражение или вычисление, которое даёт `number`, `dimension`, `percentage` или `calc-keyword`.

### Возвращаемое значение

Абсолютное значение `<calc-sum>`.

-   Если числовое значение `<calc-sum>` положительное или равно `0⁺`, функция возвращает `<calc-sum>`.
-   Иначе возвращается `-1 * <calc-sum>`.

## Описание

Функцию `abs()` можно использовать, чтобы значение всегда оставалось положительным. Например, пользовательское свойство `--font-size` можно обернуть в `abs()`, и отрицательное значение превратится в положительное.

В браузерах без поддержки `abs()` тот же результат можно получить функцией [`max()`](max.md): `max(var(--lh), -1 * var(--lh))` всегда возвращает большее из двух значений, то есть абсолютную величину.

## Спецификации

-   [CSS Values and Units Module Level 4](https://drafts.csswg.org/css-values/#sign-funcs)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.abs"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <h1>Заголовок</h1>
    <div class="gradient"></div>
    ```

=== "CSS"

    ```css
    :root {
    	--font-size: -2rem;
    	--deg: -45deg;
    }

    h1 {
    	font-size: abs(var(--font-size));
    }

    .gradient {
    	height: 4rem;
    	background-image: linear-gradient(abs(var(--deg)), blue, red);
    }
    ```

При `--font-size: -2rem` размер шрифта становится `2rem`. Угол `-45deg` превращается в `45deg`, поэтому градиент начинается с синего и переходит к красному.

## Ссылки

-   Функция [`abs()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/abs) <sup><small>MDN</small></sup>
-   [`sign()`](sign.md)
-   [`max()`](max.md)
-   [`calc()`](calc.md)
