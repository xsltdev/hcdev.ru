---
description: Функция translateY() перемещает элемент по вертикали на двумерной плоскости.
---

# translateY()

Функция **`translateY()`** перемещает элемент по вертикали на двумерной плоскости. Результат имеет тип `<transform-function>`.

!!!note "Примечание"

	`translateY(ty)` эквивалентна `translate(0, ty)` или `translate3d(0, ty, 0)`.

## Синтаксис

```css
/* Значения <length-percentage> */
transform: translateY(200px);
transform: translateY(50%);
```

### Значения

`<length-percentage>`

: `<length>` или `<percentage>` — ордината (вертикальная координата Y) вектора `[0, ty]`. В декартовой системе это сдвиг вдоль оси Y. Процент считается относительно высоты опорного блока, заданного свойством [`transform-box`](transform-box.md).

## Спецификации

-   [CSS Transforms Module Level 1](https://drafts.csswg.org/css-transforms/#funcdef-transform-translatey)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.transform-function.translateY"></bndby-browser-compat>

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
    	transform: translateY(10px);
    	background-color: pink;
    }
    ```

## Ссылки

-   Функция [`translateY()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/transform-function/translateY) <sup><small>MDN</small></sup>
-   [`translate()`](translate-function.md)
-   [`translateX()`](translatex.md)
-   [`transform`](transform.md)
-   [`translate`](translate.md)
