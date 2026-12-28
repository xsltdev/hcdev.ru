---
description: Функция rotateX() поворачивает элемент вокруг горизонтальной оси X без деформации.
---

# rotateX()

Функция **`rotateX()`** задаёт преобразование, которое поворачивает элемент вокруг оси X (горизонтальной) без деформации. Результат имеет тип `<transform-function>`.

Ось поворота проходит через начало, заданное свойством [`transform-origin`](transform-origin.md).

!!!note "Примечание"

	`rotateX(a)` эквивалентна `rotate3d(1, 0, 0, a)`.

!!!note "Примечание"

	В отличие от поворотов на плоскости, композиция трёхмерных поворотов обычно не коммутативна: порядок применения влияет на результат.

## Синтаксис

```css
rotateX(a)
```

### Значения

`a`

: Угол `<angle>`. Положительный угол поворачивает по часовой стрелке, отрицательный — против.

## Спецификации

-   [CSS Transforms Module Level 2](https://drafts.csswg.org/css-transforms-2/#funcdef-rotatex)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.transform-function.rotateX"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div>Обычный</div>
    <div class="rotated">Повёрнутый</div>
    ```

=== "CSS"

    ```css
    div {
    	width: 80px;
    	height: 80px;
    	background-color: skyblue;
    }

    .rotated {
    	transform: rotateX(45deg);
    	background-color: pink;
    }
    ```

## Ссылки

-   Функция [`rotateX()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/transform-function/rotateX) <sup><small>MDN</small></sup>
-   [`transform`](transform.md)
-   [`rotate`](rotate.md)
-   [`rotate3d()`](rotate3d.md)
-   [`rotateY()`](rotatey.md)
-   [`rotateZ()`](rotatez.md)
