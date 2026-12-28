---
description: Функция cos() возвращает косинус угла или числа, интерпретируемого как радианы. Результат лежит в диапазоне от −1 до 1.
---

# cos()

Функция **`cos()`** — тригонометрическая функция, которая возвращает косинус числа. Результат лежит в диапазоне от `-1` до `1`. Аргумент должен давать `<number>` или угол; число без единицы интерпретируется как радианы. Поэтому `cos(45deg)`, `cos(0.125turn)` и `cos(3.14159 / 4)` дают одно и то же значение, примерно `0.707`.

## Синтаксис

```css
/* Одно значение <angle> */
width: calc(100px * cos(45deg));
width: calc(100px * cos(0.125turn));
width: calc(100px * cos(0.785398163rad));

/* Одно значение <number> */
width: calc(100px * cos(63.673));
width: calc(100px * cos(2 * 0.125));

/* Другие значения */
width: calc(100px * cos(pi));
width: calc(100px * cos(e / 2));
```

### Значения

Функция `cos(angle)` принимает один параметр.

`angle`

: Вычисление, которое даёт `<number>` или угол. Число без единицы интерпретируется как количество радиан.

### Возвращаемое значение

Косинус угла всегда даёт число от `−1` до `1`.

-   Если `angle` равен `infinity`, `-infinity` или `NaN`, результат равен `NaN`.

## Описание

Функцию `cos()` можно использовать, чтобы сохранить размер повёрнутого блока. После поворота функцией `rotate()` элемент выходит за исходные границы. Если повернуть квадрат `100px` на `45deg`, получившийся ромб будет шире и выше исходного квадрата. Чтобы вписать ромб в исходный квадрат, размеры уменьшают по формуле `width = height = 100px * cos(45deg) = 100px * 0.707 = 70.7px`. Дополнительно корректируют `transform-origin` и добавляют `translate()`, чтобы поправить положение.

## Спецификации

-   [CSS Values and Units Module Level 4](https://drafts.csswg.org/css-values/#trig-funcs)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.cos"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="original-square"></div>
    <div class="rotated-diamond"></div>
    <div class="rotated-scaled-diamond"></div>
    ```

=== "CSS"

    ```css
    body {
    	display: flex;
    	justify-content: center;
    	align-items: center;
    	gap: 50px;
    	min-height: 100vh;
    }

    div.original-square {
    	width: 100px;
    	height: 100px;
    	background-color: blue;
    }

    div.rotated-diamond {
    	width: 100px;
    	height: 100px;
    	background-color: red;
    	transform: rotate(45deg);
    }

    div.rotated-scaled-diamond {
    	width: calc(100px * cos(45deg));
    	height: calc(100px * cos(45deg));
    	margin: calc(100px / 4 * cos(45deg));
    	transform: rotate(45deg);
    	transform-origin: center;
    	background-color: green;
    }
    ```

Зелёный ромб уменьшен с помощью `cos(45deg)` и помещается в ту же область, что и исходный синий квадрат.

## Ссылки

-   Функция [`cos()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/cos) <sup><small>MDN</small></sup>
-   [`sin()`](sin.md)
-   [`tan()`](tan.md)
-   [`asin()`](asin.md)
-   [`acos()`](acos.md)
-   [`atan()`](atan.md)
-   [`atan2()`](atan2.md)
