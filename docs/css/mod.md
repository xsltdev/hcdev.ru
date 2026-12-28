---
description: Функция mod() возвращает остаток от деления первого параметра на второй. Знак результата совпадает со знаком делителя.
---

# mod()

Функция **`mod()`** возвращает остаток от деления первого параметра на второй, похоже на оператор остатка в JavaScript (`%`). Остаток — это значение, которое остаётся после деления делимого на делитель. Знак результата всегда совпадает со знаком делителя.

Вычисление выполняется как `a - (Math.floor(a / b) * b)`. Например, `mod(21, -4)` возвращает `-3`. При делении `21` на `-4` получается `-5.25`, после округления вниз — `-6`. Произведение `-6` и `-4` равно `24`. Вычитание `24` из `21` даёт остаток `-3`.

## Синтаксис

```css
/* Число <number> без единиц */
line-height: mod(7, 2); /* 1 */
line-height: mod(14, 5); /* 4 */
line-height: mod(3.5, 2); /* 1.5 */

/* Проценты и размерности с единицами */
margin: mod(15%, 2%); /* 1% */
margin: mod(18px, 4px); /* 2px */
margin: mod(19rem, 5rem); /* 4rem */
margin: mod(29vmin, 6vmin); /* 5vmin */
margin: mod(1000px, 29rem); /* 72px, если размер шрифта корня равен 16px */

/* Отрицательные и положительные значения */
rotate: mod(100deg, 30deg); /* 10deg */
rotate: mod(135deg, -90deg); /* -45deg */
rotate: mod(-70deg, 20deg); /* 10deg */
rotate: mod(-70deg, -15deg); /* -10deg */

/* Вычисления */
scale: mod(10 * 2, 1.7); /* 1.3 */
rotate: mod(10turn, 18turn / 3); /* 4turn */
transition-duration: mod(20s / 2, 3000ms * 2); /* 4s */
```

### Значения

Функция `mod(dividend, divisor)` принимает два значения через запятую. Оба параметра должны быть одного типа: число, размерность или `percentage`. Единицы могут различаться, но тип размерности должен совпадать, например `length`, `angle`, `time` или `frequency`.

`dividend`

: Вычисление, которое даёт `<number>`, `<dimension>` или `<percentage>` и представляет делимое.

`divisor`

: Вычисление, которое даёт `<number>`, `<dimension>` или `<percentage>` и представляет делитель.

### Возвращаемое значение

`<number>`, `<dimension>` или `<percentage>` того же типа, что и параметры, — остаток от деления.

-   Если `divisor` равен `0`, результат равен `NaN`.
-   Если `dividend` равен бесконечности, результат равен `NaN`.
-   Если `divisor` положительный, результат положительный (`0⁺`); если `divisor` отрицательный, результат отрицательный (`0⁻`).

## Спецификации

-   [CSS Values and Units Module Level 4](https://drafts.csswg.org/css-values/#funcdef-mod)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.mod"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="item">1</div>
    <div class="item">2</div>
    <div class="item">3</div>
    <div class="item">4</div>
    ```

=== "CSS"

    ```css
    .item {
    	margin: mod(18px, 4px);
    	rotate: mod(100deg, 30deg);
    	width: 4rem;
    	height: 4rem;
    	background: steelblue;
    	color: white;
    }
    ```

`mod(18px, 4px)` даёт отступ `2px`, а `mod(100deg, 30deg)` поворачивает элемент на `10deg`.

## Ссылки

-   Функция [`mod()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/mod) <sup><small>MDN</small></sup>
-   [`round()`](round.md)
-   [`rem()`](rem.md)
