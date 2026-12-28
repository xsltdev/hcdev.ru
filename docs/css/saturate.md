---
description: Функция saturate() повышает или понижает насыщенность изображения и используется в filter и backdrop-filter.
---

# saturate()

Функция **`saturate()`** повышает или понижает насыщенность входного изображения. Её используют как значение свойств [`filter`](filter.md) и [`backdrop-filter`](backdrop-filter.md).

!!!note "Примечание"

	`saturate()` задаётся как матричная операция над цветом RGB. Она не переводит цвет в модель HSL, которая нелинейна, поэтому тон и светлота исходного цвета могут не сохраниться.

## Синтаксис

```css
/* Полностью ненасыщенное */
saturate(0)

/* Без изменений */
saturate()
saturate(1)
saturate(100%)

/* Насыщенность 60% */
saturate(.6)
saturate(60%)

/* Двойная насыщенность */
saturate(2)
saturate(200%)
```

### Значения

`<number>` или `<percentage>`

: Степень преобразования. Значение меньше `100%` снижает насыщенность, больше `100%` — повышает. `0%` полностью обесцвечивает изображение, `100%` оставляет его без изменений. Отрицательные значения недопустимы. Начальное значение для интерполяции — `1`. Значение по умолчанию — `1`.

### Возвращаемое значение

Значение типа `<filter-function>`.

## Спецификации

-   [Filter Effects Module Level 1](https://drafts.csswg.org/filter-effects/#funcdef-filter-saturate)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.filter-function.saturate"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg height="0" role="none">
    	<filter id="saturate20" color-interpolation-filters="sRGB">
    		<feColorMatrix type="saturate" values="0.2" />
    	</filter>
    </svg>
    <img class="css-filter" src="photo.jpg" alt="Пример изображения" />
    <img class="svg-filter" src="photo.jpg" alt="Пример изображения" />
    <img src="photo.jpg" alt="Пример изображения" />
    ```

=== "CSS"

    ```css
    .css-filter {
    	filter: saturate(0.2);
    }

    .svg-filter {
    	filter: url("#saturate20");
    }
    ```

Следующие объявления дают один и тот же эффект:

```css
filter: saturate(0.2);
filter: saturate(20%);
filter: url("#saturate20");
```

## Ссылки

-   Функция [`saturate()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/filter-function/saturate) <sup><small>MDN</small></sup>
-   [`sepia()`](sepia.md)
-   [`filter`](filter.md)
-   [`backdrop-filter`](backdrop-filter.md)
