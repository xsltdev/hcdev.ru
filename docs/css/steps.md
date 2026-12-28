---
description: Функция steps() делит время перехода на заданное число равных интервалов и меняет значение скачками.
---

# steps()

Функция **`steps()`** задаёт переход, который делит входное время на указанное число интервалов равной длины. Такие ступенчатые функции иногда называют лестничными.

## Синтаксис

```css
/* Разное число интервалов */
steps(2, end)
steps(4, jump-end)
steps(12, end)

/* Разные позиции скачка */
steps(3, jump-start)
steps(3, jump-end)
steps(3, jump-none)
steps(3, jump-both)
```

### Значения

`<integer>`

: Число равноудалённых интервалов, или «шагов». Должно быть положительным целым больше `0`, кроме случая, когда второй параметр равен `jump-none`: тогда число должно быть больше `1`.

`<step-position>`

: Задаёт, когда происходит скачок между значениями. Если параметр опущен, используется `end`.

`jump-start` или `start`

: Первый шаг происходит в начале анимации.

`jump-end` или `end`

: Последний шаг происходит в конце анимации.

`jump-none`

: Нет ни раннего, ни позднего скачка.

`jump-both`

: Есть и ранний, и поздний скачок.

## Описание

Функция `steps()` делит длительность анимации на равные интервалы. Например, `steps(4, end)` делит анимацию на четыре равных интервала: значения меняются в конце каждого интервала, кроме последнего изменения, которое происходит в конце анимации.

Если у анимации несколько сегментов, указанное число шагов применяется к каждому сегменту. Например, при трёх сегментах и `steps(2)` всего будет шесть шагов, по два на сегмент.

## Спецификации

-   [CSS Easing Functions Level 1](https://drafts.csswg.org/css-easing/#step-easing-functions)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.easing-function.steps"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="box"></div>
    ```

=== "CSS"

    ```css
    .box {
    	width: 80px;
    	height: 80px;
    	background-color: skyblue;
    	animation: slide 2s steps(4, end) infinite;
    }

    @keyframes slide {
    	from {
    		transform: translateX(0);
    	}
    	to {
    		transform: translateX(200px);
    	}
    }
    ```

Допустимые записи:

```css
/* Пять шагов со скачком в конце */
steps(5, end)

/* Два шага со скачком в начале */
steps(2, start)

/* Второй параметр по умолчанию */
steps(2)
```

Недопустимые записи:

```css
/* Первый параметр должен быть <integer>, а не вещественным числом */
steps(2.0, jump-end)

/* Число шагов должно быть положительным */
steps(-3, start)

/* Число шагов должно быть не меньше 1 */
steps(0, jump-none)
```

## Ссылки

-   Функция [`steps()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/easing-function/steps) <sup><small>MDN</small></sup>
-   [`cubic-bezier()`](cubic-bezier.md)
-   [`linear()`](linear.md)
-   [`animation-timing-function`](animation-timing-function.md)
-   [`transition-timing-function`](transition-timing-function.md)
