---
description: Функция cubic-bezier() задаёт плавную кривую перехода через две контрольные точки кубической кривой Безье.
---

# cubic-bezier()

Функция **`cubic-bezier()`** создаёт плавный переход по кубической кривой Безье. Как `easing-function` она сглаживает начало и конец интерполяции.

## Синтаксис

```css
cubic-bezier(0.25, 0.1, 0.25, 1);
cubic-bezier(0.1, -0.6, 0.2, 0);
cubic-bezier(0, 0, 1, 1);
```

### Значения

Функция принимает четыре параметра — координаты двух контрольных точек.

`<x1>`

: Координата X первой контрольной точки. Должна быть в диапазоне `[0, 1]`.

`<y1>`

: Координата Y первой контрольной точки.

`<x2>`

: Координата X второй контрольной точки. Должна быть в диапазоне `[0, 1]`.

`<y2>`

: Координата Y второй контрольной точки.

## Описание

Кубическая кривая Безье сопоставляет входной прогресс выходному: `0.0` — начальное состояние, `1.0` — конечное. Если кривая недопустима, CSS игнорирует всё свойство.

Кривая задаётся четырьмя точками P0, P1, P2 и P3. В CSS точка P0 закреплена в `(0, 0)`, точка P3 — в `(1, 1)`, а P1 и P2 задаются параметрами `(<x1>, <y1>)` и `(<x2>, <y2>)`.

Если ординаты P1 или P2 выходят за диапазон `[0, 1]`, значение может выйти за конечное состояние и вернуться. В анимации это даёт эффект «отскока». Некоторые свойства ограничивают выход за допустимый диапазон. Например, компонент цвета больше `255` или меньше `0` в [`rgb()`](rgb.md) обрезается до ближайшего допустимого значения.

## Спецификации

-   [CSS Easing Functions Level 1](https://drafts.csswg.org/css-easing/#cubic-bezier-easing-functions)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.easing-function.cubic-bezier"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div tabindex="0">
    	<span></span>
    </div>
    ```

=== "CSS"

    ```css
    div {
    	margin: 8px auto;
    	padding: 8px;
    	width: 256px;
    	border-radius: 40px;
    	background-color: wheat;
    }

    span {
    	display: block;
    	width: 64px;
    	height: 64px;
    	border-radius: 50%;
    	background: tomato;
    	transition: translate 0.3s cubic-bezier(0.3, 0.8, 0.3, 2.3);
    }

    div:hover span,
    div:focus span {
    	translate: 192px 0;
    }
    ```

Значение `2.3` у второй контрольной точки выходит за `[0, 1]`, поэтому шар «выпрыгивает» за конечную позицию и возвращается.

## Ссылки

-   Функция [`cubic-bezier()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/easing-function/cubic-bezier) <sup><small>MDN</small></sup>
-   [`linear()`](linear.md)
-   [`steps()`](steps.md)
-   [`rgb()`](rgb.md)
-   [`animation-timing-function`](animation-timing-function.md)
-   [`transition-timing-function`](transition-timing-function.md)
