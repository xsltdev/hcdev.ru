---
description: Функция scale3d() изменяет размер элемента в трёхмерном пространстве по осям X, Y и Z.
---

# scale3d()

Функция **`scale3d()`** задаёт преобразование, которое изменяет размер элемента в трёхмерном пространстве. Масштаб задаётся вектором `[sx, sy, sz]`, поэтому оси можно масштабировать по-разному. Результат имеет тип `<transform-function>`.

Если все три координаты равны, масштабирование равномерное и пропорции сохраняются. Если координата вне диапазона `[-1, 1]`, элемент растёт по этой оси; внутри диапазона — уменьшается. Отрицательное значение даёт центральную симметрию. Значение `1` ничего не меняет.

## Синтаксис

```css
scale3d(sx, sy, sz)
```

### Значения

`sx`

: `<number>` — горизонтальная составляющая вектора масштаба.

`sy`

: `<number>` — вертикальная составляющая.

`sz`

: `<number>` — составляющая по оси Z.

## Спецификации

-   [CSS Transforms Module Level 2](https://drafts.csswg.org/css-transforms-2/#funcdef-scale3d)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.transform-function.scale3d"></bndby-browser-compat>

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
    	transform: perspective(500px) scale3d(2, 0.7, 0.2) translateZ(100px);
    	background-color: pink;
    }
    ```

Смещение начала преобразования:

```css
.scaled {
	transform: perspective(500px) scale3d(2, 0.7, 0.2) translateZ(100px);
	transform-origin: left;
	background-color: pink;
}
```

## Ссылки

-   Функция [`scale3d()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/transform-function/scale3d) <sup><small>MDN</small></sup>
-   [`transform`](transform.md)
-   [`scale`](scale.md)
-   [`scaleZ()`](scalez.md)
-   [`translate3d()`](translate3d.md)
-   [`rotate3d()`](rotate3d.md)
