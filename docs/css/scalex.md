---
description: Функция scaleX() изменяет размер элемента вдоль горизонтальной оси X.
---

# scaleX()

Функция **`scaleX()`** задаёт преобразование, которое изменяет размер элемента вдоль оси X (по горизонтали). Результат имеет тип `<transform-function>`.

Она умножает абсциссу каждой точки элемента на постоянный коэффициент. При коэффициенте `1` получается тождественное преобразование. Масштабирование неравномерное, углы обычно не сохраняются, кроме кратных 90°. `scaleX(-1)` задаёт осевую симметрию относительно вертикальной оси, проходящей через начало, заданное [`transform-origin`](transform-origin.md).

!!!note "Примечание"

	`scaleX(sx)` эквивалентна `scale(sx, 1)` или `scale3d(sx, 1, 1)`.

## Синтаксис

```css
scaleX(s)
```

### Значения

`s`

: `<number>` — коэффициент масштаба по абсциссе (горизонтальной координате X) каждой точки элемента.

## Спецификации

-   [CSS Transforms Module Level 1](https://drafts.csswg.org/css-transforms/#funcdef-transform-scalex)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.transform-function.scaleX"></bndby-browser-compat>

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
    	transform: scaleX(0.6);
    	background-color: pink;
    }
    ```

## Ссылки

-   Функция [`scaleX()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/transform-function/scaleX) <sup><small>MDN</small></sup>
-   [`scaleY()`](scaley.md)
-   [`scaleZ()`](scalez.md)
-   [`transform`](transform.md)
-   [`scale`](scale.md)
-   [`transform-origin`](transform-origin.md)
