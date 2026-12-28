---
description: Функция superellipse() задаёт кривизну эллипса и используется для формы углов напрямую или через ключевые слова corner-shape.
---

# superellipse()

Функция **`superellipse()`** задаёт кривизну эллипса и используется, чтобы указать форму углов напрямую или через ключевые слова `<corner-shape-value>`.

## Синтаксис

```css
superellipse(infinity)
superellipse(4)
superellipse(1.7)
superellipse(0)
superellipse(-2.8)
superellipse(-3)
superellipse(-infinity)
```

### Значения

`<number>`

: Число в диапазоне от `-infinity` до `infinity` включительно.

### Возвращаемое значение

Форма суперэллипса.

## Описание

Функция `superellipse()` возвращает форму суперэллипса, которой задают значения [`corner-shape`](corner-shape.md). Суперэллипс — замкнутая симметричная кривая между прямоугольником и эллипсом. Он похож на эллипс, который сохраняет геометрические особенности двух своих осей.

Форма суперэллипса вычисляется по изменённому уравнению эллипса. Обычный эллипс с центром в начале координат задаётся так:

`x² / a² + y² / b² = 1`

Переменные `a` и `b` — радиусы эллипса, а `x` и `y` — точки на его окружности. Круг — это эллипс, у которого радиусы равны.

Суперэллипс получается, если заменить показатель `2` на `2ᴷ`, где `K` — аргумент функции `superellipse()`. Этот параметр меняет кривизну:

-   `K = 0` даёт прямую линию. Это значение соответствует ключевому слову `bevel` и скошенным углам.
-   `K = 1` даёт обычный эллипс и соответствует ключевому слову `round`.
-   `K > 1` делает форму ближе к квадрату; `2` соответствует ключевому слову `squircle`.
-   `K = infinity` даёт идеальный квадрат и соответствует ключевому слову `square`. Значения `K` от `10` и выше почти неотличимы от квадрата.
-   Отрицательные `K` дают вогнутую кривую: углы изгибаются внутрь. `K = -1` соответствует `scoop`, а `-infinity` — `notch`.

Суперэллипс с параметром `K` симметричен суперэллипсу с обратным значением.

!!!note "Примечание"

	Для одного и того же `K` функция всегда возвращает одну и ту же форму. Внешний вид угла у двух элементов всё же может отличаться, если различаются размер блока или значения `border-radius`.

## Спецификации

-   [CSS Borders and Box Decorations Module Level 4](https://drafts.csswg.org/css-borders-4/#funcdef-superellipse)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.superellipse"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="box">superellipse(2)</div>
    ```

=== "CSS"

    ```css
    .box {
    	width: 180px;
    	height: 180px;
    	background-color: orange;
    	border-radius: 45px;
    	corner-shape: superellipse(2);
    	display: flex;
    	align-items: center;
    	justify-content: center;
    }
    ```

Значение `superellipse(2)` соответствует ключевому слову `squircle`: углы ближе к квадрату, чем у обычного скругления.

## Ссылки

-   Функция [`superellipse()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/superellipse) <sup><small>MDN</small></sup>
-   [`corner-shape`](corner-shape.md)
-   [`border-radius`](border-radius.md)
