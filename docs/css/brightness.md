---
description: Функция brightness() линейно умножает яркость элемента или изображения, делая его светлее или темнее.
---

# brightness()

Функция **`brightness()`** применяет линейный множитель к элементу или входному изображению и делает его светлее или темнее. Её используют как значение свойств [`filter`](filter.md) и [`backdrop-filter`](backdrop-filter.md).

## Синтаксис

```css
/* Полностью чёрный */
brightness(0);

/* Без изменений */
brightness();
brightness(1);
brightness(100%);

/* Яркость 60% */
brightness(0.6);
brightness(60%);

/* Двойная яркость */
brightness(2);
brightness(200%);
```

### Значения

`<number>` или `<percentage>`

: Степень преобразования. Значение меньше `100%` затемняет входное изображение или элемент, значение больше `100%` осветляет его. Значение `0%` даёт полностью чёрный результат, `100%` оставляет вход без изменений. Значения от `0%` до `100%` — линейные множители эффекта. Значения больше `100%` допустимы и дают более яркий результат. Начальное значение для интерполяции — `1`. Отрицательные значения недопустимы. Значение по умолчанию — `1`.

### Возвращаемое значение

Значение типа `filter-function`.

## Описание

Эквивалентный SVG-фильтр строится через `<feComponentTransfer>` с одинаковым `slope` у `<feFuncR>`, `<feFuncG>` и `<feFuncB>`.

## Спецификации

-   [Filter Effects Module Level 1](https://drafts.csswg.org/filter-effects/#funcdef-filter-brightness)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.filter-function.brightness"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p class="dim">Пониженная яркость.</p>
    <p>Обычная яркость.</p>
    <p class="bright">Повышенная яркость.</p>
    ```

=== "CSS"

    ```css
    p {
    	padding: 0.25rem;
    	font-size: 1.25rem;
    	font-family: sans-serif;
    	background-color: magenta;
    	color: palegoldenrod;
    	border: 1em solid rebeccapurple;
    }

    p.dim {
    	filter: brightness(50%);
    }

    p.bright {
    	filter: brightness(200%);
    }
    ```

Фильтр `brightness()` применяется ко всему элементу: содержимому, рамке и фону.

## Ссылки

-   Функция [`brightness()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/filter-function/brightness) <sup><small>MDN</small></sup>
-   [`filter`](filter.md)
-   [`backdrop-filter`](backdrop-filter.md)
-   [`blur()`](blur.md)
-   [`contrast()`](contrast.md)
-   [`drop-shadow()`](drop-shadow.md)
-   [`grayscale()`](grayscale.md)
-   [`hue-rotate()`](hue-rotate.md)
-   [`invert()`](invert.md)
-   [`opacity()`](opacity-function.md)
-   [`saturate()`](saturate.md)
-   [`sepia()`](sepia.md)
