---
description: Функция translateX() перемещает элемент по горизонтали на двумерной плоскости.
---

# translateX()

Функция **`translateX()`** перемещает элемент по горизонтали на двумерной плоскости. Результат имеет тип `<transform-function>`.

!!!note "Примечание"

	`translateX(tx)` эквивалентна `translate(tx, 0)` или `translate3d(tx, 0, 0)`.

## Синтаксис

```css
/* Значения <length-percentage> */
transform: translateX(200px);
transform: translateX(50%);
```

### Значения

`<length-percentage>`

: `<length>` или `<percentage>` — абсцисса (горизонтальная составляющая X) вектора `[tx, 0]`. В декартовой системе это сдвиг вдоль оси X. Процент считается относительно ширины опорного блока, заданного свойством [`transform-box`](transform-box.md).

## Спецификации

-   [CSS Transforms Module Level 1](https://drafts.csswg.org/css-transforms/#funcdef-transform-translatex)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.transform-function.translateX"></bndby-browser-compat>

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
    	transform: translateX(10px); /* Эквивалентно translate(10px) */
    	background-color: pink;
    }
    ```

## Ссылки

-   Функция [`translateX()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/transform-function/translateX) <sup><small>MDN</small></sup>
-   [`translate()`](translate-function.md)
-   [`translateY()`](translatey.md)
-   [`transform`](transform.md)
-   [`translate`](translate.md)
