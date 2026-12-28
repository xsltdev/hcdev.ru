---
description: Функция skewX() наклоняет элемент по горизонтали на двумерной плоскости.
---

# skewX()

Функция **`skewX()`** задаёт преобразование, которое наклоняет элемент в горизонтальном направлении на двумерной плоскости. Результат имеет тип `<transform-function>`.

Это отображение сдвига: абсцисса каждой точки изменяется на величину, пропорциональную заданному углу и расстоянию до начала координат. Чем дальше точка от начала, тем больше добавляемое смещение.

!!!note "Примечание"

	`skewX(a)` эквивалентна `skew(a)`.

## Синтаксис

```css
skewX(a)
```

### Значения

`a`

: Угол, на который элемент искажается вдоль абсциссы (горизонтальной координаты X).

## Спецификации

-   [CSS Transforms Module Level 1](https://drafts.csswg.org/css-transforms/#funcdef-transform-skewx)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.transform-function.skewX"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div>Обычный</div>
    <div class="skewed">Наклонённый</div>
    ```

=== "CSS"

    ```css
    div {
    	width: 80px;
    	height: 80px;
    	background-color: skyblue;
    }

    .skewed {
    	transform: skewX(10deg); /* Эквивалентно skew(10deg) */
    	background-color: pink;
    }
    ```

## Ссылки

-   Функция [`skewX()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/transform-function/skewX) <sup><small>MDN</small></sup>
-   [`skew()`](skew.md)
-   [`skewY()`](skewy.md)
-   [`transform`](transform.md)
-   [`translate`](translate.md)
-   [`scale`](scale.md)
-   [`rotate`](rotate.md)
