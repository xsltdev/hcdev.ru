---
description: Функция rect() создаёт прямоугольник на заданных расстояниях от верхнего и левого краёв содержащего блока.
---

# rect()

Функция **`rect()`** создаёт прямоугольник на заданном расстоянии от верхнего и левого краёв содержащего блока. Это функция базовой формы типа `<basic-shape>`. Её можно использовать в [`offset-path`](offset-path.md), чтобы задать прямоугольный путь движения, в [`clip-path`](clip-path.md), чтобы задать область обрезки, и в `border-shape`, чтобы задать форму рамки.

## Синтаксис

```css
offset-path: rect(0 1% auto 3% round 0 1px);
clip-path: rect(50px 70px 80% 20%);
border-shape: rect(10px 500px 130px 20px round 20px);
```

### Значения

Прямоугольник задаётся четырьмя смещениями, начиная с верхнего края и далее по часовой стрелке, и необязательным ключевым словом `round` с параметром `border-radius`. Каждое смещение может быть `<length>`, `<percentage>` или ключевым словом `auto`.

`<length-percentage>`

: Расстояние верхнего, правого, нижнего или левого края прямоугольника от верхнего или левого края содержащего блока. Первое (верх) и третье (низ) значения — расстояния от верхнего края, второе (право) и четвёртое (лево) — от левого. Правое и нижнее значения ограничиваются левым и верхним, чтобы края не пересекались. Например, `rect(10px 0 0 20px)` ограничивается до `rect(10px 20px 10px 20px)`.

`auto`

: Совмещает соответствующий край прямоугольника с краем содержащего блока. Для первого (верх) или четвёртого (лево) значения `auto` равно `0`, для второго (право) или третьего (низ) — `100%`.

`round <'border-radius'>`

: Радиус скругления углов в том же синтаксисе, что и сокращение [`border-radius`](border-radius.md). Параметр необязателен.

## Спецификации

-   [CSS Shapes Module Level 1](https://drafts.csswg.org/css-shapes-1/#funcdef-basic-shape-rect)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.basic-shape.rect"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="container">
    	Прямоугольный путь 1
    	<div class="path rect-path-1">→</div>
    </div>
    <div class="container">
    	Прямоугольный путь 2
    	<div class="path rect-path-2">→</div>
    </div>
    <div class="container">
    	Прямоугольный путь 3
    	<div class="path rect-path-3">→</div>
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
    	margin: 15px;
    	text-align: center;
    }

    .path {
    	width: 40px;
    	height: 40px;
    	background-color: red;
    	position: absolute;
    	animation: move 10s linear infinite;
    }

    .rect-path-1 {
    	offset-path: rect(50px 150px 200px 50px round 20%);
    }

    .rect-path-2 {
    	offset-path: rect(50px auto 200px 50px round 20%);
    }

    .rect-path-3 {
    	offset-path: rect(50px auto 200px auto);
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

Первый путь задаёт все четыре края и скругляет углы на `20%`. Во втором правый край равен `auto`, то есть `100%`. В третьем левый и правый края равны `auto`, а скругление опущено.

## Ссылки

-   Функция [`rect()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/basic-shape/rect) <sup><small>MDN</small></sup>
-   [`inset()`](inset.md)
-   [`xywh()`](xywh.md)
-   [`clip-path`](clip-path.md)
-   [`offset-path`](offset-path.md)
