---
description: Функция scale() изменяет размер элемента на двумерной плоскости, отдельно по горизонтали и вертикали.
---

# scale()

Функция **`scale()`** задаёт преобразование, которое изменяет размер элемента на двумерной плоскости. Масштаб задаётся вектором `[sx, sy]`, поэтому горизонталь и вертикаль можно масштабировать по-разному. Результат имеет тип `<transform-function>`.

Если обе координаты равны, масштабирование равномерное и пропорции элемента сохраняются. Если координата вне диапазона `[-1, 1]`, элемент растёт по этой оси; внутри диапазона — уменьшается. Отрицательное значение даёт центральную симметрию по этой оси. Значение `1` ничего не меняет.

!!!note "Примечание"

	`scale()` масштабирует только в 2D. Для трёхмерного масштаба используйте [`scale3d()`](scale3d.md).

## Синтаксис

```css
scale(sx)

scale(sx, sy)
```

### Значения

`sx`

: `<number>` или `<percentage>` — горизонтальная составляющая вектора масштаба.

`sy`

: `<number>` или `<percentage>` — вертикальная составляющая. Если опущена, равна `sx`, и масштабирование сохраняет пропорции.

## Доступность

Анимации масштабирования могут провоцировать мигрень. Если такие анимации нужны, дайте пользователю способ их отключить. Учитывайте медиафункцию `prefers-reduced-motion`.

## Спецификации

-   [CSS Transforms Module Level 1](https://drafts.csswg.org/css-transforms/#funcdef-transform-scale)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.transform-function.scale"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div>Обычный</div>
    <div class="scaled">Масштабированный</div>
    ```

=== "CSS"

    ```css
    div {
    	width: 80px;
    	height: 80px;
    	background-color: skyblue;
    }

    .scaled {
    	transform: scale(0.7); /* Эквивалентно scaleX(0.7) scaleY(0.7) */
    	background-color: pink;
    }
    ```

Раздельный масштаб по осям и смещение начала:

```css
.scaled {
	transform: scale(2, 0.5); /* Эквивалентно scaleX(2) scaleY(0.5) */
	transform-origin: left;
	background-color: pink;
}
```

## Ссылки

-   Функция [`scale()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/transform-function/scale) <sup><small>MDN</small></sup>
-   [`transform`](transform.md)
-   [`scale`](scale.md)
-   [`scale3d()`](scale3d.md)
-   [`scaleX()`](scalex.md)
-   [`scaleY()`](scaley.md)
