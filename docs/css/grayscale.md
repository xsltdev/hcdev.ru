---
description: Функция grayscale() преобразует входное изображение в оттенки серого и используется в свойствах filter и backdrop-filter.
---

# grayscale()

Функция **`grayscale()`** преобразует входное изображение в оттенки серого. Её используют как значение свойств [`filter`](filter.md) и [`backdrop-filter`](backdrop-filter.md).

## Синтаксис

```css
/* Без преобразования */
grayscale(0);

/* Полное преобразование в оттенки серого */
grayscale();
grayscale(1);
grayscale(100%);

/* Преобразование на 60% */
grayscale(0.6);
grayscale(60%);
```

### Значения

`<number>` или `<percentage>`

: Степень преобразования. Значение `100%` даёт полностью серое изображение, `0%` оставляет вход без изменений. Значения от `0%` до `100%` — линейные множители эффекта. Значения больше `100%` допустимы, но эффект ограничивается `100%`. Начальное значение для интерполяции — `0`. Значение по умолчанию — `1`.

### Возвращаемое значение

Значение типа `filter-function`.

## Описание

Эквивалентный SVG-фильтр строится через `<feColorMatrix>` с матрицей преобразования цвета.

## Спецификации

-   [Filter Effects Module Level 1](https://drafts.csswg.org/filter-effects/#funcdef-filter-grayscale)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.filter-function.grayscale"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <img class="css-filter" src="flag.jpg" alt="Флаг" />
    <img src="flag.jpg" alt="Флаг" />
    ```

=== "CSS"

    ```css
    .css-filter {
    	filter: grayscale(0.7);
    }
    ```

Значение `grayscale(70%)` частично обесцвечивает изображение; исходная картинка рядом остаётся цветной.

## Ссылки

-   Функция [`grayscale()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/filter-function/grayscale) <sup><small>MDN</small></sup>
-   [`filter`](filter.md)
-   [`backdrop-filter`](backdrop-filter.md)
-   [`blur()`](blur.md)
-   [`brightness()`](brightness.md)
-   [`contrast()`](contrast.md)
-   [`drop-shadow()`](drop-shadow.md)
-   [`hue-rotate()`](hue-rotate.md)
-   [`invert()`](invert.md)
-   [`opacity()`](opacity-function.md)
-   [`saturate()`](saturate.md)
-   [`sepia()`](sepia.md)
