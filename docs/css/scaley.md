---
description: Функция scaleY() изменяет размер элемента вдоль вертикальной оси Y.
---

# scaleY()

Функция **`scaleY()`** задаёт преобразование, которое изменяет размер элемента вдоль оси Y (по вертикали). Результат имеет тип `<transform-function>`.

Она умножает ординату каждой точки элемента на постоянный коэффициент. При коэффициенте `1` получается тождественное преобразование. Масштабирование неравномерное, углы не сохраняются. `scaleY(-1)` задаёт осевую симметрию относительно горизонтальной оси, проходящей через начало, заданное [`transform-origin`](transform-origin.md).

!!!note "Примечание"

	`scaleY(sy)` эквивалентна `scale(1, sy)` или `scale3d(1, sy, 1)`.

	`transform: rotateX(180deg);` даёт тот же визуальный результат, что и `transform: scaleY(-1);`.

## Синтаксис

```css
scaleY(s)
```

### Значения

`s`

: `<number>` — коэффициент масштаба по ординате (вертикальной координате Y) каждой точки элемента.

## Спецификации

-   [CSS Transforms Module Level 1](https://drafts.csswg.org/css-transforms/#funcdef-transform-scaley)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.transform-function.scaleY"></bndby-browser-compat>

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
    	transform: scaleY(0.6);
    	background-color: pink;
    }
    ```

## Ссылки

-   Функция [`scaleY()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/transform-function/scaleY) <sup><small>MDN</small></sup>
-   [`scaleX()`](scalex.md)
-   [`scaleZ()`](scalez.md)
-   [`transform`](transform.md)
-   [`scale`](scale.md)
-   [`transform-origin`](transform-origin.md)
