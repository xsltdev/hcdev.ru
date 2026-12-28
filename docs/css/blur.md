---
description: Функция blur() применяет гауссово размытие к входному изображению и используется в свойствах filter и backdrop-filter.
---

# blur()

Функция **`blur()`** — это `filter-function`, которая применяет гауссово размытие к входному изображению.

## Синтаксис

```css
/* Без размытия */
blur();
blur(0);

/* Размытие с радиусом 8px */
blur(8px);

/* Размытие с радиусом 1.17rem */
blur(1.17rem);
```

### Значения

`length`

: Радиус размытия. Это стандартное отклонение гауссовой функции, то есть насколько сильно соседние пиксели смешиваются друг с другом. Чем больше значение, тем сильнее размытие. Значение `0` оставляет вход без изменений. Начальное значение для интерполяции — `0`. Проценты и отрицательные значения недопустимы. Значение по умолчанию — `0`.

### Возвращаемое значение

Значение типа `filter-function`.

## Описание

Функция принимается в значениях свойств [`filter`](filter.md) и [`backdrop-filter`](backdrop-filter.md), а также как параметр функции `filter()`.

Тот же эффект можно получить SVG-фильтром `<feGaussianBlur>`: значение `stdDeviation` задаёт радиус размытия.

## Спецификации

-   [Filter Effects Module Level 1](https://drafts.csswg.org/filter-effects/#funcdef-filter-blur)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.filter-function.blur"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg height="0" role="none">
    	<filter id="blur35" color-interpolation-filters="sRGB">
    		<feGaussianBlur stdDeviation="3.5" />
    	</filter>
    </svg>

    <img class="css-filter" src="flag.jpg" alt="Флаг" />
    <img class="svg-filter" src="flag.jpg" alt="Флаг" />
    ```

=== "CSS"

    ```css
    .css-filter {
    	filter: blur(3.5px);
    }

    .svg-filter {
    	filter: url("#blur35");
    }
    ```

Объявления `filter: blur(3.5px)` и `filter: url("#blur35")` дают одинаковый результат.

## Ссылки

-   Функция [`blur()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/filter-function/blur) <sup><small>MDN</small></sup>
-   [`filter`](filter.md)
-   [`backdrop-filter`](backdrop-filter.md)
-   [`brightness()`](brightness.md)
-   [`contrast()`](contrast.md)
-   [`drop-shadow()`](drop-shadow.md)
-   [`grayscale()`](grayscale.md)
-   [`hue-rotate()`](hue-rotate.md)
-   [`invert()`](invert.md)
-   [`opacity()`](opacity-function.md)
-   [`saturate()`](saturate.md)
-   [`sepia()`](sepia.md)
