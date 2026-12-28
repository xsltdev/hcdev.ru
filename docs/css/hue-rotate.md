---
description: Функция hue-rotate() поворачивает тон элемента и его содержимого. Используется в свойствах filter и backdrop-filter.
---

# hue-rotate()

Функция **`hue-rotate()`** поворачивает тон элемента и его содержимого. Её используют как значение свойств [`filter`](filter.md) и [`backdrop-filter`](backdrop-filter.md).

!!!note "Примечание"

	`hue-rotate()` задаётся как матричная операция над цветом RGB. Функция не переводит цвет в модель HSL, поэтому насыщенность и светлота исходного цвета могут измениться, особенно у насыщенных цветов.

## Синтаксис

```css
/* Без поворота */
hue-rotate();
hue-rotate(0deg);

/* Поворот на пол-оборота */
hue-rotate(-180deg);
hue-rotate(540deg);
hue-rotate(200grad);
hue-rotate(3.14159rad);
hue-rotate(0.5turn);
```

### Значения

`angle`

: Относительное изменение тона входного образца. Значение `0deg` оставляет вход без изменений. Положительный поворот увеличивает значение тона, отрицательный уменьшает. Начальное значение для интерполяции — `0`. Минимума и максимума нет: для `hue-rotate(Ndeg)` эффект равен `N` по модулю 360. Значение по умолчанию — `0deg`.

### Возвращаемое значение

Значение типа `filter-function`.

## Описание

Эквивалентный SVG-фильтр строится через `<feColorMatrix>` с `type="hueRotate"` и углом в градусах.

## Спецификации

-   [Filter Effects Module Level 1](https://drafts.csswg.org/filter-effects/#funcdef-filter-hue-rotate)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.filter-function.hue-rotate"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p>Текст, фон и рамка сдвинуты по тону.</p>
    ```

=== "CSS"

    ```css
    p {
    	filter: hue-rotate(-60deg);
    	padding: 0.5rem;
    	font-size: 2rem;
    	font-family: sans-serif;
    	text-shadow: 2px 2px blue;
    	background-color: magenta;
    	color: goldenrod;
    	border: 1em solid rebeccapurple;
    	box-shadow:
    		inset -5px -5px red,
    		5px 5px yellow;
    }
    ```

Фильтр `hue-rotate()` сдвигает тон всего элемента, включая содержимое, рамку и фон.

## Ссылки

-   Функция [`hue-rotate()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/filter-function/hue-rotate) <sup><small>MDN</small></sup>
-   [`filter`](filter.md)
-   [`backdrop-filter`](backdrop-filter.md)
-   [`blur()`](blur.md)
-   [`brightness()`](brightness.md)
-   [`contrast()`](contrast.md)
-   [`drop-shadow()`](drop-shadow.md)
-   [`grayscale()`](grayscale.md)
-   [`invert()`](invert.md)
-   [`opacity()`](opacity-function.md)
-   [`saturate()`](saturate.md)
-   [`sepia()`](sepia.md)
-   [`hsl()`](hsl.md)
