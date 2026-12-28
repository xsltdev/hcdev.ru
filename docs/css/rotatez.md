---
description: Функция rotateZ() поворачивает элемент вокруг оси Z без деформации.
---

# rotateZ()

Функция **`rotateZ()`** задаёт преобразование, которое поворачивает элемент вокруг оси Z без деформации. Результат имеет тип `<transform-function>`.

Ось поворота проходит через начало, заданное свойством [`transform-origin`](transform-origin.md).

!!!note "Примечание"

	`rotateZ(a)` эквивалентна [`rotate()`](rotate-function.md) или `rotate3d(0, 0, 1, a)`.

!!!note "Примечание"

	В отличие от поворотов на плоскости, композиция трёхмерных поворотов обычно не коммутативна: порядок применения влияет на результат.

## Синтаксис

```css
rotateZ(a)
```

### Значения

`a`

: Угол `<angle>`. Положительный угол поворачивает по часовой стрелке, отрицательный — против.

## Спецификации

-   [CSS Transforms Module Level 2](https://drafts.csswg.org/css-transforms-2/#funcdef-rotatez)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.transform-function.rotateZ"></bndby-browser-compat>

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
    	transform: rotateZ(45deg);
    	background-color: pink;
    }
    ```

## Ссылки

-   Функция [`rotateZ()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/transform-function/rotateZ) <sup><small>MDN</small></sup>
-   [`transform`](transform.md)
-   [`rotate`](rotate.md)
-   [`rotate()`](rotate-function.md)
-   [`rotate3d()`](rotate3d.md)
