---
description: Функция lch() задаёт цвет в пространстве LCH через светлоту, насыщенность и тон.
---

# lch()

Функция **`lch()`** задаёт цвет в пространстве LCH: светлота, насыщенность (chroma) и тон. Используется та же ось `L`, что и у функции [`lab()`](lab.md) пространства CIELab, но вместо прямоугольных координат применяются полярные `C` и `H`.

## Синтаксис

```css
/* Абсолютные значения */
lch(29.2345% 44.2 27);
lch(52.2345% 72.2 56.2);
lch(52.2345% 72.2 56.2 / 0.5);

/* Относительные значения */
lch(from green l c h / 0.5);
lch(from #123456 calc(l + 10) c h);
lch(from hsl(180 100% 50%) calc(l - 10) c h);
lch(from var(--color-value) l c h / calc(alpha - 0.1));
```

### Значения

Абсолютная запись: `lch(L C H[ / A])`.

`L`

: Светлота: `<number>` от `0` до `100`, `<percentage>` от `0%` до `100%` или `none`. Число `0` соответствует чёрному, `100` — белому. В `lch()` это воспринимаемая светлота, а не светлота модели HSL.

`C`

: Насыщенность: `<number>`, `<percentage>` или `none`. Минимум полезного значения — `0`, на практике максимум обычно не превышает `230`. Для `C` значение `100%` равно `150`.

`H`

: Тон: `<number>`, угол или `none` (эквивалентно `0deg`).

`A`

: Необязательная прозрачность. Если не указана, по умолчанию `100%`.

!!!note "Примечание"

	Обычно в CSS `100%` равно числу `1`. Для `lch()` это не так: `100%` равно `100` для `L` и `150` для `C`.

Относительная запись: `lch(from <color> L C H[ / A])`. Каналы исходного цвета доступны как `l`, `c`, `h` и `alpha`.

Углы тона в `lch()` отличаются от углов в пространствах sRGB (`hsl()`, `hwb()`) и Oklab (`oklch()`). В `hsl()` значение `0deg` соответствует красному. В CIELab `0deg` соответствует пурпурному, а красный находится примерно на `41deg`.

## Спецификации

-   [CSS Color Module Level 4](https://drafts.csswg.org/css-color/#lab-colors)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.color.lch"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div data-color="blue-dark"></div>
    <div data-color="blue"></div>
    <div data-color="blue-light"></div>
    ```

=== "CSS"

    ```css
    div {
    	height: 50px;
    	margin: 10px;
    	border: 1px solid black;
    }

    [data-color="blue-dark"] {
    	background-color: lch(10% 100 240);
    }

    [data-color="blue"] {
    	background-color: lch(50% 100 240);
    }

    [data-color="blue-light"] {
    	background-color: lch(90% 100 240);
    }
    ```

При одинаковых `C` и `H` изменение `L` меняет воспринимаемую светлоту цвета.

## Ссылки

-   Функция [`lch()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/color_value/lch) <sup><small>MDN</small></sup>
-   [`lab()`](lab.md)
-   [`oklch()`](oklch.md)
-   [`hsl()`](hsl.md)
-   [`hwb()`](hwb.md)
-   [`color`](color.md)
