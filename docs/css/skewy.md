---
description: Функция skewY() наклоняет элемент по вертикали на двумерной плоскости.
---

# skewY()

Функция **`skewY()`** задаёт преобразование, которое наклоняет элемент в вертикальном направлении на двумерной плоскости. Результат имеет тип `<transform-function>`.

Это отображение сдвига: ордината каждой точки изменяется на величину, пропорциональную заданному углу и расстоянию до начала координат. Чем дальше точка от начала, тем больше добавляемое смещение.

## Синтаксис

```css
skewY(a)
```

### Значения

`a`

: Угол, на который элемент искажается вдоль ординаты (вертикальной координаты Y).

## Спецификации

-   [CSS Transforms Module Level 1](https://drafts.csswg.org/css-transforms/#funcdef-transform-skewy)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.transform-function.skewY"></bndby-browser-compat>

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
    	transform: skewY(40deg);
    	background-color: pink;
    }
    ```

## Ссылки

-   Функция [`skewY()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/transform-function/skewY) <sup><small>MDN</small></sup>
-   [`skew()`](skew.md)
-   [`skewX()`](skewx.md)
-   [`transform`](transform.md)
-   [`translate`](translate.md)
-   [`scale`](scale.md)
-   [`rotate`](rotate.md)
