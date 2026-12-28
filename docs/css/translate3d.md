---
description: Функция translate3d() перемещает элемент в трёхмерном пространстве по осям X, Y и Z.
---

# translate3d()

Функция **`translate3d()`** перемещает элемент в трёхмерном пространстве. Результат имеет тип `<transform-function>`.

Преобразование задаётся трёхмерным вектором `[tx, ty, tz]`. Его координаты определяют, насколько элемент сдвигается в каждом направлении.

## Синтаксис

```css
translate3d(tx, ty, tz)
```

### Значения

`tx`

: `<length>` или `<percentage>` — абсцисса (горизонтальная составляющая X) вектора `[tx, ty, tz]`.

`ty`

: `<length>` или `<percentage>` — ордината (вертикальная составляющая Y) вектора `[tx, ty, tz]`.

`tz`

: `<length>` — составляющая Z вектора. Процент здесь недопустим: в этом случае свойство, содержащее преобразование, считается недействительным.

## Спецификации

-   [CSS Transforms Module Level 2](https://drafts.csswg.org/css-transforms-2/#funcdef-translate3d)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.transform-function.translate3d"></bndby-browser-compat>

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
    	/* Эквивалентно perspective(500px) translateX(10px) */
    	transform: perspective(500px) translate3d(10px, 0, 0px);
    	background-color: pink;
    }
    ```

Сдвиг по осям Z и X:

```css
.moved {
	transform: perspective(500px) translate3d(10px, 0, 100px);
	background-color: pink;
}
```

## Ссылки

-   Функция [`translate3d()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/transform-function/translate3d) <sup><small>MDN</small></sup>
-   [`translate()`](translate-function.md)
-   [`translateX()`](translatex.md)
-   [`translateY()`](translatey.md)
-   [`translateZ()`](translatez.md)
-   [`transform`](transform.md)
-   [`translate`](translate.md)
