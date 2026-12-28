---
description: Функция invert() инвертирует цветовые выборки входного изображения и используется в свойствах filter и backdrop-filter.
---

# invert()

Функция **`invert()`** инвертирует цветовые выборки входного изображения. Её используют как значение свойств [`filter`](filter.md) и [`backdrop-filter`](backdrop-filter.md).

## Синтаксис

```css
/* Без инверсии */
invert(0);

/* Полная инверсия */
invert();
invert(1);
invert(100%);

/* Инверсия на 60% */
invert(0.6);
invert(60%);
```

### Значения

`<number>` или `<percentage>`

: Степень преобразования. Значение `100%` полностью инвертирует изображение, `0%` оставляет вход без изменений. Значения от `0%` до `100%` — линейные множители эффекта. Значения больше `100%` допустимы, но эффект ограничивается `100%`. Отрицательные значения недопустимы. Начальное значение для интерполяции — `0`. Значение по умолчанию — `1`.

### Возвращаемое значение

Значение типа `filter-function`.

## Описание

Эквивалентный SVG-фильтр строится через `<feComponentTransfer>` с табличными значениями у `<feFuncR>`, `<feFuncG>` и `<feFuncB>`. Например, `invert(70%)` соответствует `tableValues="0.7 0.3"`.

## Спецификации

-   [Filter Effects Module Level 1](https://drafts.csswg.org/filter-effects/#funcdef-filter-invert)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.filter-function.invert"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <img class="css-filter" src="flag.jpg" alt="Флаг" />
    <img src="flag.jpg" alt="Флаг" />
    ```

=== "CSS"

    ```css
    .css-filter {
    	filter: invert(0.7);
    }
    ```

Значение `invert(70%)` частично инвертирует цвета изображения.

## Ссылки

-   Функция [`invert()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/filter-function/invert) <sup><small>MDN</small></sup>
-   [`filter`](filter.md)
-   [`backdrop-filter`](backdrop-filter.md)
-   [`blur()`](blur.md)
-   [`brightness()`](brightness.md)
-   [`contrast()`](contrast.md)
-   [`drop-shadow()`](drop-shadow.md)
-   [`grayscale()`](grayscale.md)
-   [`hue-rotate()`](hue-rotate.md)
-   [`opacity()`](opacity-function.md)
-   [`saturate()`](saturate.md)
-   [`sepia()`](sepia.md)
