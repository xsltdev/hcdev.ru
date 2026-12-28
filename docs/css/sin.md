---
description: Функция sin() возвращает синус числа или угла — значение от −1 до 1.
---

# sin()

Функция **`sin()`** — тригонометрическая функция, которая возвращает синус числа, то есть значение от `-1` до `1`. Функция принимает одно вычисление, которое должно дать `<number>` или угол. Безразмерное число трактуется как радианы. Поэтому `sin(45deg)`, `sin(0.125turn)` и `sin(3.14159 / 4)` дают одно и то же значение, примерно `0.707`.

## Синтаксис

```css
/* Одно значение <angle> */
width: calc(100px * sin(45deg));
width: calc(100px * sin(0.25turn));
width: calc(100px * sin(1.0471967rad));

/* Одно значение <number> */
width: calc(100px * sin(63.673));
width: calc(100px * sin(2 * 0.125));

/* Другие значения */
width: calc(100px * sin(pi / 2));
width: calc(100px * sin(e / 4));
```

### Значения

Функция `sin(angle)` принимает один параметр.

`angle`

: Вычисление, которое даёт `<number>` или угол. Безразмерные числа трактуются как радианы.

### Возвращаемое значение

Синус угла всегда даёт число от `−1` до `1`.

-   Если `angle` равен `infinity`, `-infinity` или `NaN`, результат — `NaN`.
-   Если `angle` равен `0⁻`, результат — `0⁻`.

## Спецификации

-   [CSS Values and Units Module Level 4](https://drafts.csswg.org/css-values/#trig-funcs)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.sin"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div></div>
    ```

=== "CSS"

    ```css
    div {
    	background-color: red;
    	width: calc(sin(30deg) * 100px);
    	height: calc(sin(30deg) * 100px);
    }
    ```

`sin(30deg)` возвращает `0.5`, поэтому блок получает ширину и высоту `50px`.

Синус можно использовать и для длительности анимации:

```css
div {
	animation-name: myAnimation;
	animation-duration: calc(sin(0.25turn) * 1s);
}
```

В этом случае длительность будет `1s`.

## Ссылки

-   Функция [`sin()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/sin) <sup><small>MDN</small></sup>
-   [`cos()`](cos.md)
-   [`tan()`](tan.md)
-   [`asin()`](asin.md)
-   [`acos()`](acos.md)
-   [`atan()`](atan.md)
-   [`atan2()`](atan2.md)
