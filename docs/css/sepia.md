---
description: Функция sepia() переводит изображение в сепию, придавая ему более тёплый жёлто-коричневый вид.
---

# sepia()

Функция **`sepia()`** переводит входное изображение в сепию и делает его теплее, с жёлто-коричневым оттенком. Её используют как значение свойств [`filter`](filter.md) и [`backdrop-filter`](backdrop-filter.md).

## Синтаксис

```css
/* Без преобразования в сепию */
sepia(0)

/* Полное преобразование в сепию */
sepia()
sepia(1)
sepia(100%)

/* Преобразование на 60% */
sepia(.6)
sepia(60%)
```

### Значения

`<number>` или `<percentage>`

: Степень преобразования. `100%` применяет полную сепию, `0%` оставляет изображение без изменений. Значения между `0%` и `100%` линейно масштабируют эффект. Значения больше `100%` допустимы, но эффект ограничивается `100%`. Отрицательные значения недопустимы. Начальное значение для интерполяции — `0`. Значение по умолчанию — `1`.

### Возвращаемое значение

Значение типа `<filter-function>`.

## Спецификации

-   [Filter Effects Module Level 1](https://drafts.csswg.org/filter-effects/#funcdef-filter-sepia)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.filter-function.sepia"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg height="0" role="none">
    	<filter id="sepia70" color-interpolation-filters="sRGB">
    		<feColorMatrix
    			type="matrix"
    			values="0.5751 0.5383 0.1323 0 0
    					0.2443 0.7802 0.1176 0 0
    					0.1904 0.3738 0.3917 0 0
    					0 0 0 1 0" />
    	</filter>
    </svg>
    <img class="css-filter" src="photo.jpg" alt="Пример изображения" />
    <img class="svg-filter" src="photo.jpg" alt="Пример изображения" />
    <img src="photo.jpg" alt="Пример изображения" />
    ```

=== "CSS"

    ```css
    .css-filter {
    	filter: sepia(0.7);
    }

    .svg-filter {
    	filter: url("#sepia70");
    }
    ```

Следующие объявления дают один и тот же эффект:

```css
filter: sepia(0.7);
filter: sepia(70%);
filter: url("#sepia70");
```

## Ссылки

-   Функция [`sepia()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/filter-function/sepia) <sup><small>MDN</small></sup>
-   [`saturate()`](saturate.md)
-   [`filter`](filter.md)
-   [`backdrop-filter`](backdrop-filter.md)
