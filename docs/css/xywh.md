---
description: Функция xywh() создаёт прямоугольник по смещениям от левого и верхнего краёв и по ширине и высоте.
---

# xywh()

Функция **`xywh()`** создаёт прямоугольник по заданным расстояниям от левого (`x`) и верхнего (`y`) краёв содержащего блока и по заданным ширине (`w`) и высоте (`h`). Это функция базовой формы типа `<basic-shape>`. Её можно использовать в [`offset-path`](offset-path.md), чтобы задать прямоугольный путь движения, в [`clip-path`](clip-path.md), чтобы задать область обрезки, и в [`border-shape`](border-shape.md), чтобы задать форму рамки.

## Синтаксис

```css
offset-path: xywh(0 1% 2px 3% round 0 1px 2% 3px);
clip-path: xywh(1px 2% 3px 4em round 0 1% 2px 3em);
border-shape: xywh(5% 5% 90% 90% round 20px);
```

### Значения

`<length-percentage>`

: Значения координат `x` и `y` прямоугольника.

`<length-percentage [0,∞]>`

: Неотрицательные значения ширины и высоты прямоугольника. Минимум может быть нулём, максимум не ограничен.

`round <'border-radius'>`

: Радиус скругления углов прямоугольника в том же синтаксисе, что и сокращение [`border-radius`](border-radius.md). Параметр необязателен.

## Спецификации

-   [CSS Shapes Module Level 1](https://drafts.csswg.org/css-shapes-1/#funcdef-basic-shape-xywh)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.basic-shape.xywh"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="container">
    	Прямоугольный путь 1
    	<div class="path xywh-path-1">→</div>
    </div>
    <div class="container">
    	Прямоугольный путь 2
    	<div class="path xywh-path-2">→</div>
    </div>
    ```

=== "CSS"

    ```css
    .container {
    	position: relative;
    	display: inline-block;
    	width: 200px;
    	height: 200px;
    	border: 1px solid black;
    	margin: 30px;
    	text-align: center;
    }

    .path {
    	width: 50px;
    	height: 50px;
    	position: absolute;
    	background-color: magenta;
    	animation: move 10s linear infinite;
    }

    .xywh-path-1 {
    	offset-path: xywh(20px 20px 100% 100% round 10%);
    }

    .xywh-path-2 {
    	offset-path: xywh(20px 30% 150% 200%);
    }

    @keyframes move {
    	0% {
    		offset-distance: 0%;
    	}
    	100% {
    		offset-distance: 100%;
    	}
    }
    ```

Первый путь смещён на `20px` от левого и верхнего краёв содержащего блока и совпадает с ним по размеру. Стрелка внутри блока следует скруглению `10%` на углах пути.

Во втором пути высота `200%` делает прямоугольник вдвое выше содержащего блока. На углах без `round` стрелка ведёт себя иначе.

## Ссылки

-   Функция [`xywh()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/basic-shape/xywh) <sup><small>MDN</small></sup>
-   [`inset()`](inset-function.md)
-   [`rect()`](rect.md)
-   [`border-shape`](border-shape.md)
-   [`clip-path`](clip-path.md)
-   [`offset-path`](offset-path.md)
