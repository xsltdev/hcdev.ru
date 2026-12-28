---
description: Функция opacity() задаёт прозрачность входного изображения и используется в свойствах filter и backdrop-filter.
---

# opacity()

Функция **`opacity()`** применяет прозрачность к входному изображению. Её используют как значение свойств [`filter`](filter.md) и [`backdrop-filter`](backdrop-filter.md).

!!!note "Примечание"

	Функция похожа на свойство [`opacity`](opacity.md). Разница в том, что для фильтров некоторые браузеры используют аппаратное ускорение.

## Синтаксис

```css
/* Полностью прозрачный */
opacity(0);

/* Без изменений */
opacity();
opacity(1);
opacity(100%);

/* Прозрачность 60% */
opacity(0.6);
opacity(60%);
```

### Значения

`<number>` или `<percentage>`

: Степень преобразования. Значение `0%` делает вход полностью прозрачным, `100%` оставляет его без изменений. Значения от `0%` до `100%` — линейные множители эффекта. Значения больше `100%` допустимы, но эффект ограничивается `100%`. Начальное значение для интерполяции — `1`. Значение по умолчанию — `1`.

### Возвращаемое значение

Значение типа `filter-function`.

## Описание

Эквивалентный SVG-фильтр строится через `<feComponentTransfer>` и `<feFuncA>`. Например, `opacity(70%)` соответствует `tableValues="0 0.7"`.

## Спецификации

-   [Filter Effects Module Level 1](https://drafts.csswg.org/filter-effects/#funcdef-filter-opacity)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.filter-function.opacity"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <img class="css-filter" src="flag.jpg" alt="Флаг" />
    <img src="flag.jpg" alt="Флаг" />
    ```

=== "CSS"

    ```css
    .css-filter {
    	filter: opacity(0.7);
    }
    ```

Значение `opacity(70%)` делает изображение частично прозрачным.

## Ссылки

-   Функция [`opacity()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/filter-function/opacity) <sup><small>MDN</small></sup>
-   [`opacity`](opacity.md)
-   [`filter`](filter.md)
-   [`backdrop-filter`](backdrop-filter.md)
-   [`blur()`](blur.md)
-   [`brightness()`](brightness.md)
-   [`contrast()`](contrast.md)
-   [`drop-shadow()`](drop-shadow.md)
-   [`grayscale()`](grayscale.md)
-   [`hue-rotate()`](hue-rotate.md)
-   [`invert()`](invert.md)
-   [`saturate()`](saturate.md)
-   [`sepia()`](sepia.md)
