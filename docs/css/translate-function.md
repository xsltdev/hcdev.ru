---
description: Функция translate() перемещает элемент по горизонтали и вертикали на двумерной плоскости.
---

# translate()

Функция **`translate()`** перемещает элемент в горизонтальном и/или вертикальном направлении. Результат имеет тип `<transform-function>`.

Преобразование задаётся двумерным вектором `[tx, ty]`. Его координаты определяют, насколько элемент сдвигается в каждом направлении.

## Синтаксис

```css
/* Одно значение <length-percentage> */
transform: translate(200px);
transform: translate(50%);

/* Два значения <length-percentage> */
transform: translate(100px, 200px);
transform: translate(100px, 50%);
transform: translate(30%, 200px);
transform: translate(30%, 50%);
```

### Значения

Одно значение `<length-percentage>`

: `<length>` или `<percentage>` — абсцисса (горизонтальная составляющая X) вектора `[tx, 0]`. Ордината равна `0`. Например, `translate(2px)` эквивалентна `translate(2px, 0)`. Процент считается относительно ширины опорного блока, заданного свойством [`transform-box`](transform-box.md).

Два значения `<length-percentage>`

: Два значения `<length>` или `<percentage>` задают абсциссу и ординату вектора `[tx, ty]`. Первый процент считается относительно ширины, второй — относительно высоты опорного блока [`transform-box`](transform-box.md).

## Спецификации

-   [CSS Transforms Module Level 1](https://drafts.csswg.org/css-transforms/#funcdef-transform-translate)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.transform-function.translate"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div>Неподвижный</div>
    <div class="moved">Сдвинутый</div>
    <div>Неподвижный</div>
    ```

=== "CSS"

    ```css
    div {
    	width: 60px;
    	height: 60px;
    	background-color: skyblue;
    }

    .moved {
    	/* Эквивалентно translateX(10px) или translate(10px, 0) */
    	transform: translate(10px);
    	background-color: pink;
    }
    ```

Сдвиг по обеим осям:

```css
.moved {
	transform: translate(10px, 10px);
	background-color: pink;
}
```

## Ссылки

-   Функция [`translate()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/transform-function/translate) <sup><small>MDN</small></sup>
-   [`translateX()`](translatex.md)
-   [`translateY()`](translatey.md)
-   [`translateZ()`](translatez.md)
-   [`translate3d()`](translate3d.md)
-   [`transform`](transform.md)
-   [`translate`](translate.md)
