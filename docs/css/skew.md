---
description: Функция skew() наклоняет элемент на двумерной плоскости по горизонтали и вертикали.
---

# skew()

Функция **`skew()`** задаёт преобразование, которое наклоняет элемент на двумерной плоскости. Результат имеет тип `<transform-function>`.

Это отображение сдвига (трансвенкция): каждая точка элемента смещается на угол в горизонтальном и вертикальном направлениях. Эффект такой, будто углы элемента потянули вдоль заданного угла.

Координаты каждой точки изменяются на величину, пропорциональную заданному углу и расстоянию до начала координат. Чем дальше точка от начала, тем больше добавляемое смещение.

## Синтаксис

```css
skew(ax)

skew(ax, ay)
```

### Значения

`ax`

: Угол, на который элемент искажается вдоль оси X.

`ay`

: Угол, на который элемент искажается вдоль оси Y. Если значение опущено, используется `0`, и наклон получается чисто горизонтальным.

## Спецификации

-   [CSS Transforms Module Level 1](https://drafts.csswg.org/css-transforms/#funcdef-transform-skew)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.transform-function.skew"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div>Обычный</div>
    <div class="skewed">Наклонённый</div>
    ```

=== "CSS"

    ```css
    body {
    	margin: 20px;
    }

    div {
    	width: 80px;
    	height: 80px;
    	background-color: skyblue;
    }

    .skewed {
    	transform: skew(10deg); /* Эквивалентно skewX(10deg) */
    	background-color: pink;
    }
    ```

Наклон по обеим осям:

```css
.skewed {
	transform: skew(10deg, 10deg);
	background-color: pink;
}
```

## Ссылки

-   Функция [`skew()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/transform-function/skew) <sup><small>MDN</small></sup>
-   [`skewX()`](skewx.md)
-   [`skewY()`](skewy.md)
-   [`transform`](transform.md)
-   [`translate`](translate.md)
-   [`scale`](scale.md)
-   [`rotate`](rotate.md)
