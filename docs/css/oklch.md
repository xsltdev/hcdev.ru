---
description: Функция oklch() задаёт цвет в цилиндрическом пространстве Oklab через светлоту, насыщенность и тон.
---

# oklch()

Функция **`oklch()`** задаёт цвет в пространстве Oklab. Это цилиндрическая форма [`oklab()`](oklab.md): та же ось светлоты `L`, но вместо прямоугольных координат используются полярные насыщенность `C` и тон `h`.

## Синтаксис

```css
/* Абсолютные значения */
oklch(40.1% 0.123 21.57);
oklch(59.69% 0.156 49.77);
oklch(59.69% 0.156 49.77 / 0.5);

/* Относительные значения */
oklch(from green l c h / 0.5);
oklch(from #123456 calc(l + 0.1) c h);
oklch(from hsl(180 100% 50%) calc(l - 0.1) c h);
oklch(from var(--color) l c h / calc(alpha - 0.1));
```

### Значения

Абсолютная запись: `oklch(L C H[ / A])`.

`L`

: Светлота: число от `0` до `1`, процент от `0%` до `100%` или `none`. `0%` соответствует чёрному, `100%` — белому. В `oklch()` это воспринимаемая светлота, а не светлота модели HSL.

`C`

: Насыщенность (chroma): число, процент или `none`. Минимум полезного значения — `0`, на практике максимум обычно не превышает `0.5`. Для `C` значение `100%` равно `0.4`.

`H`

: Тон: число, угол или `none`. Углы тона в Oklab отличаются от углов в sRGB (`hsl()`, `hwb()`) и CIELAB (`lch()`).

`A`

: Необязательная прозрачность: число от `0` до `1`, процент или `none`. По умолчанию `1` (`100%`).

Относительная запись: `oklch(from <color> L C H[ / A])`. Ключевые слова `l`, `c`, `h` и `alpha` обозначают каналы исходного цвета.

!!!note "Примечание"

	В отличие от многих других величин CSS, для канала `C` в `oklch()` значение `100%` равно числу `0.4`, а не `1`.

## Спецификации

-   [CSS Color Module Level 4](https://drafts.csswg.org/css-color/#ok-lab)
-   [CSS Color Module Level 5](https://drafts.csswg.org/css-color-5/#relative-Oklch)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.color.oklch"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="swatch absolute">oklch(70% 0.15 145)</div>
    <div class="swatch relative">относительно teal</div>
    ```

=== "CSS"

    ```css
    .swatch {
    	padding: 1rem;
    	margin-block: 0.5rem;
    	color: white;
    	font-family: sans-serif;
    }

    .absolute {
    	background: oklch(70% 0.15 145);
    }

    .relative {
    	background: oklch(from teal calc(l + 0.1) c h);
    }
    ```

## Ссылки

-   Функция [`oklch()`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/color_value/oklch) <sup><small>MDN</small></sup>
-   [`oklab()`](oklab.md)
-   [`lch()`](lch.md)
-   [`color`](color.md)
