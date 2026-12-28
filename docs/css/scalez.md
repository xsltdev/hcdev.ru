---
description: Функция scaleZ() изменяет размер элемента вдоль оси Z в трёхмерном пространстве.
---

# scaleZ()

Функция **`scaleZ()`** задаёт преобразование, которое изменяет размер элемента вдоль оси Z. Результат имеет тип `<transform-function>`.

Она умножает координату Z каждой точки на постоянный коэффициент. При коэффициенте `1` получается тождественное преобразование. Масштабирование неравномерное, углы не сохраняются. `scaleZ(-1)` задаёт осевую симметрию относительно оси Z, проходящей через начало, заданное [`transform-origin`](transform-origin.md).

Чтобы увидеть эффект, на родителе обычно задают перспективу и `transform-style: preserve-3d`.

!!!note "Примечание"

	`scaleZ(sz)` эквивалентна `scale3d(1, 1, sz)`.

## Синтаксис

```css
scaleZ(s)
```

### Значения

`s`

: `<number>` — коэффициент масштаба по координате Z каждой точки элемента.

## Спецификации

-   [CSS Transforms Module Level 2](https://drafts.csswg.org/css-transforms-2/#funcdef-scalez)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.transform-function.scaleZ"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div>Обычный</div>
    <div class="perspective">Сдвинутый</div>
    <div class="scaled-translated">Масштабированный</div>
    ```

=== "CSS"

    ```css
    div {
    	width: 80px;
    	height: 80px;
    	background-color: skyblue;
    }

    .perspective {
    	transform: perspective(400px) translateZ(-100px);
    	background-color: limegreen;
    }

    .scaled-translated {
    	transform: perspective(400px) scaleZ(2) translateZ(-100px);
    	background-color: pink;
    }
    ```

## Ссылки

-   Функция [`scaleZ()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/transform-function/scaleZ) <sup><small>MDN</small></sup>
-   [`scaleX()`](scalex.md)
-   [`scaleY()`](scaley.md)
-   [`scale3d()`](scale3d.md)
-   [`transform`](transform.md)
-   [`transform-origin`](transform-origin.md)
