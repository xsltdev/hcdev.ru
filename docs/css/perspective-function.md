---
description: Функция perspective() задаёт расстояние от зрителя до плоскости z = 0 и создаёт эффект перспективы для элемента.
---

# perspective()

Функция **`perspective()`** задаёт преобразование, которое определяет расстояние между зрителем и плоскостью `z = 0` — перспективу, с которой двумерный интерфейс выглядел бы трёхмерным. Результат имеет тип `<transform-function>`.

Функция `perspective()` входит в значение [`transform`](transform.md) самого преобразуемого элемента. Этим она отличается от свойств [`perspective`](perspective.md) и [`perspective-origin`](perspective-origin.md), которые задаются родителю дочернего элемента, преобразованного в трёхмерном пространстве.

## Синтаксис

```css
perspective(d)
```

### Значения

`d`

: Значение `<length>` — расстояние от зрителя до плоскости `z = 0`. Плоскость `z = 0` — это плоскость, где всё выглядит двумерным, то есть экран. Значения меньше `1px`, включая ноль, ограничиваются до `1px`. Отрицательные значения — синтаксическая ошибка.

Значения, отличные от `none`, делают элементы с положительной координатой `z` крупнее, а с отрицательной — мельче. Элементы, у которых `z` равна или больше значения перспективы, исчезают, как будто находятся за зрителем. Большие значения дают слабое преобразование, малые — сильное. `perspective(none)` соответствует перспективе с бесконечного расстояния и не меняет вид.

## Спецификации

-   [CSS Transforms Module Level 2](https://drafts.csswg.org/css-transforms-2/#funcdef-perspective)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.transform-function.perspective"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p>Без перспективы:</p>
    <div class="no-perspective-box">
    	<div class="face front">A</div>
    	<div class="face top">B</div>
    	<div class="face left">C</div>
    </div>

    <p>С перспективой (9cm):</p>
    <div class="perspective-box-far">
    	<div class="face front">A</div>
    	<div class="face top">B</div>
    	<div class="face left">C</div>
    </div>

    <p>С перспективой (4cm):</p>
    <div class="perspective-box-closer">
    	<div class="face front">A</div>
    	<div class="face top">B</div>
    	<div class="face left">C</div>
    </div>
    ```

=== "CSS"

    ```css
    .face {
    	position: absolute;
    	width: 100px;
    	height: 100px;
    	line-height: 100px;
    	font-size: 100px;
    	text-align: center;
    }

    p + div {
    	width: 100px;
    	height: 100px;
    	transform-style: preserve-3d;
    	margin-left: 100px;
    }

    .no-perspective-box {
    	transform: rotateX(-15deg) rotateY(30deg);
    }

    .perspective-box-far {
    	transform: perspective(9cm) rotateX(-15deg) rotateY(30deg);
    }

    .perspective-box-closer {
    	transform: perspective(4cm) rotateX(-15deg) rotateY(30deg);
    }

    .top {
    	background-color: skyblue;
    	transform: rotateX(90deg) translate3d(0, 0, 50px);
    }

    .left {
    	background-color: pink;
    	transform: rotateY(-90deg) translate3d(0, 0, 50px);
    }

    .front {
    	background-color: limegreen;
    	transform: translate3d(0, 0, 50px);
    }
    ```

## Ссылки

-   Функция [`perspective()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/transform-function/perspective) <sup><small>MDN</small></sup>
-   [`perspective`](perspective.md)
-   [`perspective-origin`](perspective-origin.md)
-   [`transform`](transform.md)
-   [`translate`](translate.md)
-   [`scale`](scale.md)
-   [`rotate`](rotate.md)
