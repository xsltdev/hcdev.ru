---
description: Функция rotate3d() поворачивает элемент вокруг фиксированной оси в трёхмерном пространстве без деформации.
---

# rotate3d()

Функция **`rotate3d()`** задаёт преобразование, которое поворачивает элемент вокруг фиксированной оси в трёхмерном пространстве без деформации. Результат имеет тип `<transform-function>`.

В 3D у поворота три степени свободы, которые вместе описывают одну ось. Ось задаётся вектором `[x, y, z]` и проходит через начало, заданное свойством [`transform-origin`](transform-origin.md). Если вектор не нормализован (сумма квадратов координат не равна 1), браузер нормализует его сам. Вектор, который нельзя нормализовать, например нулевой `[0, 0, 0]`, приводит к тому, что поворот игнорируется, но всё CSS-свойство остаётся действительным.

!!!note "Примечание"

	В отличие от поворотов на плоскости, композиция трёхмерных поворотов обычно не коммутативна: порядок применения влияет на результат.

## Синтаксис

```css
rotate3d(x, y, z, a)
```

### Значения

`x`

: `<number>` — координата X вектора оси поворота, положительная или отрицательная.

`y`

: `<number>` — координата Y вектора оси поворота, положительная или отрицательная.

`z`

: `<number>` — координата Z вектора оси поворота, положительная или отрицательная.

`a`

: Угол `<angle>`. Положительный угол поворачивает по часовой стрелке, отрицательный — против.

## Спецификации

-   [CSS Transforms Module Level 2](https://drafts.csswg.org/css-transforms-2/#funcdef-rotate3d)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.transform-function.rotate3d"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div>Обычный</div>
    <div class="rotated">Повёрнутый</div>
    ```

=== "CSS"

    ```css
    body {
    	perspective: 800px;
    }

    div {
    	width: 80px;
    	height: 80px;
    	background-color: skyblue;
    }

    .rotated {
    	transform: rotate3d(0, 1, 0, 60deg);
    	background-color: pink;
    }
    ```

Поворот вокруг произвольной оси:

```css
.rotated {
	transform: rotate3d(1, 2, -1, 192deg);
	background-color: pink;
}
```

## Ссылки

-   Функция [`rotate3d()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/transform-function/rotate3d) <sup><small>MDN</small></sup>
-   [`transform`](transform.md)
-   [`rotate`](rotate.md)
-   [`rotateX()`](rotatex.md)
-   [`rotateY()`](rotatey.md)
-   [`rotateZ()`](rotatez.md)
