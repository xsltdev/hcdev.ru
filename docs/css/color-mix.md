---
description: Функция color-mix() смешивает один или несколько цветов в заданном цветовом пространстве и в заданной пропорции.
---

# color-mix()

Функция **`color-mix()`** принимает один или несколько цветов `<color>` и возвращает результат их смешивания в заданном цветовом пространстве и в заданной пропорции.

## Синтаксис

```css
/* Полярное цветовое пространство */
color-mix(in hsl, hsl(200 50 80), coral);
color-mix(in hsl, hsl(200 50 80) 20%, coral 80%);

/* Прямоугольное цветовое пространство */
color-mix(in srgb, plum, #123456);
color-mix(in lab, plum 60%, #123456 50%);

/* С методом интерполяции тона */
color-mix(in lch increasing hue, hsl(200deg 50% 80%), coral);
color-mix(in lch longer hue, hsl(200deg 50% 80%) 44%, coral 16%);

/* Список цветов */
color-mix(in oklab, teal);
color-mix(in oklab, teal 20%, olive 30%, blue 50%);
color-mix(in oklab, teal, olive, blue, purple);
```

### Значения

`<color-interpolation-method>`

: Метод интерполяции. Состоит из ключевого слова `in`, цветового пространства (по умолчанию `oklab`) и необязательного `<hue-interpolation-method>` (по умолчанию `shorter hue`).

`<color>`

: Цвет для смешивания. Допустимо любое значение `<color>`.

`<percentage>`

: Доля соответствующего цвета, от `0%` до `100%`.

### Возвращаемое значение

Цвет `<color>` — результат смешивания в заданном пространстве, в указанных долях и направлении тона.

## Описание

Прямоугольные пространства: `srgb`, `srgb-linear`, `display-p3`, `a98-rgb`, `prophoto-rgb`, `rec2020`, `lab`, `oklab`, `xyz`, `xyz-d50` и `xyz-d65`.

Полярные пространства: `hsl`, `hwb`, `lch` и `oklch`. Для них можно указать `shorter hue`, `longer hue`, `increasing hue` или `decreasing hue`.

Если пространство не указано, используется `oklab`. Записи `color-mix(red, blue)` и `color-mix(in oklab, red, blue)` эквивалентны.

Для двух цветов проценты нормализуются так:

-   если оба процента опущены, каждый равен `50%`;
-   если опущен один, он равен `100%` минус другой;
-   если оба равны `0%`, функция недопустима;
-   если сумма не равна `100%`, доли нормализуются пропорционально;
-   если сумма меньше `100%`, к результату применяется множитель альфа, равный этой сумме.

Для физического смешения света подходят CIE XYZ или `srgb-linear`. Для перцептивно равномерных переходов — `oklab` и `lab`. Чтобы сохранить насыщенность, удобны `oklch` и `lch`.

## Спецификации

-   [CSS Color Module Level 5](https://drafts.csswg.org/css-color-5/#color-mix)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.color.color-mix"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <ul>
    	<li>0%</li>
    	<li>25%</li>
    	<li>50%</li>
    	<li>75%</li>
    	<li>100%</li>
    	<li></li>
    </ul>
    ```

=== "CSS"

    ```css
    ul {
    	display: flex;
    	list-style-type: none;
    	gap: 10px;
    	padding: 10px;
    }

    li {
    	padding: 10px;
    	flex: 1;
    	text-align: center;
    	outline: 3px solid #a71e14;
    }

    li:nth-child(1) {
    	background-color: color-mix(in oklab, #a71e14 0%, white);
    }

    li:nth-child(2) {
    	background-color: color-mix(in oklab, #a71e14 25%, white);
    }

    li:nth-child(3) {
    	background-color: color-mix(in oklab, #a71e14 50%, white);
    }

    li:nth-child(4) {
    	background-color: color-mix(in oklab, #a71e14 75%, white);
    }

    li:nth-child(5) {
    	background-color: color-mix(in oklab, #a71e14 100%, white);
    }

    li:nth-child(6) {
    	background-color: color-mix(in oklab, #a71e14, white);
    }
    ```

Чем выше доля `#a71e14`, тем краснее результат. Если проценты не указаны, оба цвета получают по `50%`.

## Ссылки

-   Функция [`color-mix()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/color_value/color-mix) <sup><small>MDN</small></sup>
-   [`color`](color.md)
-   [`oklab()`](oklab.md)
-   [`lch()`](lch.md)
-   [`oklch()`](oklch.md)
