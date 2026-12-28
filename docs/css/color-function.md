---
description: Функция color() задаёт цвет в явно указанном цветовом пространстве, а не в неявном sRGB.
---

# color()

Функция **`color()`** задаёт цвет в конкретном цветовом пространстве, а не в неявном пространстве sRGB, в котором работает большинство других цветовых функций.

Поддержку конкретного цветового пространства можно проверить медиафункцией `color-gamut`.

## Синтаксис

```css
/* Абсолютные значения */
color(display-p3 1 0.5 0);
color(display-p3 1 0.5 0 / 0.5);

/* Относительные значения */
color(from green srgb r g b / 0.5);
color(from #123456 xyz calc(x + 0.75) y calc(z - 0.35));
```

### Значения

Абсолютная запись: `color(colorspace c1 c2 c3[ / A])`.

`colorspace`

: Идентификатор одного из предопределённых пространств: `srgb`, `srgb-linear`, `display-p3`, `display-p3-linear`, `a98-rgb`, `prophoto-rgb`, `rec2020`, `xyz`, `xyz-d50` или `xyz-d65`.

`c1`, `c2`, `c3`

: Каждое значение — `number`, `percentage` или ключевое слово `none` (в этом случае эквивалентно `0`). Обычно диапазон `0`–`1` задаёт границы пространства. Значения вне диапазона допустимы, но выходят за гамму. Для процентов `100%` равно `1`, `0%` равно `0`.

`A`

: Необязательная прозрачность `<alpha-value>`: `0` соответствует полной прозрачности, `1` — полной непрозрачности. Ключевое слово `none` явно задаёт отсутствие канала альфа. Если канал не указан, по умолчанию используется `100%`.

Относительная запись: `color(from <color> colorspace c1 c2 c3[ / A])`. Ключевое слово `from` и исходный цвет обязательны. Если альфа выходного цвета не указана, берётся альфа исходного цвета.

В RGB-пространствах доступны каналы `r`, `g`, `b`. В пространствах CIE XYZ — каналы `x`, `y`, `z`. Канал `alpha` задаёт прозрачность. Ссылаться на `r`, `g`, `b` в XYZ-пространстве или на `x`, `y`, `z` в RGB-пространстве нельзя.

Исходный цвет может быть задан любой допустимой записью, например `hsl(0 100% 50%)`. Тогда `color(from hsl(0 100% 50%) srgb r g b)` возвращает тот же цвет.

!!!note "Примечание"

	Каналы исходного цвета приводятся к `<number>`, поэтому в вычислениях к ним нужно прибавлять числа. Сложение `<percentage>` с `<number>` не работает.

## Спецификации

-   [CSS Color Module Level 4](https://drafts.csswg.org/css-color/#color-function)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.color.color"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div data-color="red-a98-rgb"></div>
    <div data-color="green-display-p3"></div>
    <div data-color="blue-srgb"></div>
    ```

=== "CSS"

    ```css
    div {
    	width: 50px;
    	height: 50px;
    	margin: 5px;
    	display: inline-block;
    	border: 1px solid black;
    }

    [data-color="red-a98-rgb"] {
    	background-color: color(a98-rgb 1 0 0);
    }

    [data-color="green-display-p3"] {
    	background-color: color(display-p3 0 0.5 0);
    }

    [data-color="blue-srgb"] {
    	background-color: color(srgb 0 0 1);
    }
    ```

Один и тот же синтаксис `color()` задаёт цвета в разных предопределённых пространствах.

## Ссылки

-   Функция [`color()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/color_value/color) <sup><small>MDN</small></sup>
-   [`color`](color.md)
-   [`oklch()`](oklch.md)
-   [`lab()`](lab.md)
-   [`hsl()`](hsl.md)
