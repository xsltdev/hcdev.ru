---
description: Функция rotateY() поворачивает элемент вокруг вертикальной оси Y без деформации.
---

# rotateY()

Функция **`rotateY()`** задаёт преобразование, которое поворачивает элемент вокруг оси Y (вертикальной) без деформации. Результат имеет тип `<transform-function>`.

Ось поворота проходит через начало, заданное свойством [`transform-origin`](transform-origin.md).

!!!note "Примечание"

	`rotateY(a)` эквивалентна `rotate3d(0, 1, 0, a)`.

!!!note "Примечание"

	В отличие от поворотов на плоскости, композиция трёхмерных поворотов обычно не коммутативна: порядок применения влияет на результат.

## Синтаксис

```css
rotateY(a)
```

### Значения

`a`

: Угол `<angle>`. Положительный угол поворачивает по часовой стрелке, отрицательный — против.

## Спецификации

-   [CSS Transforms Module Level 2](https://drafts.csswg.org/css-transforms-2/#funcdef-rotatey)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.transform-function.rotateY"></bndby-browser-compat>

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
    	transform: rotateY(60deg);
    	background-color: pink;
    }
    ```

## Ссылки

-   Функция [`rotateY()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/transform-function/rotateY) <sup><small>MDN</small></sup>
-   [`transform`](transform.md)
-   [`rotate`](rotate.md)
-   [`rotate3d()`](rotate3d.md)
-   [`rotateX()`](rotatex.md)
-   [`rotateZ()`](rotatez.md)
