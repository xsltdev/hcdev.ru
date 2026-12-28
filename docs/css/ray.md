---
description: Функция ray() задаёт отрезок offset-path, который начинается в offset-position и идёт под указанным углом.
---

# ray()

Функция **`ray()`** задаёт отрезок [`offset-path`](offset-path.md), по которому может двигаться анимированный элемент. Этот отрезок называют лучом. Луч начинается в [`offset-position`](offset-position.md) и идёт в направлении указанного угла. Длину луча можно ограничить размером и ключевым словом `contain`.

## Синтаксис

```css
/* Все параметры */
offset-path: ray(50deg closest-corner contain at 100px 20px);

/* Два параметра, порядок не важен */
offset-path: ray(contain 200deg);

/* Один параметр */
offset-path: ray(45deg);
```

### Значения

Параметры можно указывать в любом порядке.

`angle`

: Направление луча от начальной точки. Угол `0deg` лежит на оси Y и направлен вверх, положительные углы растут по часовой стрелке.

`<size>`

: Длина отрезка — расстояние между `offset-distance` `0%` и `100%` относительно содержащего блока. Необязательный параметр; если он опущен, используется `closest-side`.

    -   `closest-side`: расстояние от начала луча до ближайшей стороны содержащего блока. Если начало лежит на крае, длина равна нулю. Если начало вне блока, край считается продолженным до бесконечности. Значение по умолчанию.
    -   `closest-corner`: расстояние до ближайшего угла содержащего блока. Если начало лежит в углу, длина равна нулю.
    -   `farthest-side`: расстояние до самой дальней стороны содержащего блока. Если начало вне блока, край считается продолженным до бесконечности.
    -   `farthest-corner`: расстояние до самого дальнего угла содержащего блока.
    -   `sides`: расстояние до точки пересечения луча с границей содержащего блока. Если начало на границе или вне её, длина равна нулю.

`contain`

: Уменьшает длину отрезка так, чтобы элемент оставался внутри содержащего блока даже при `offset-distance: 100%`. Длина уменьшается на половину ширины или высоты border box элемента — берётся большее из двух — и не становится меньше нуля. Необязательный параметр.

`at <position>`

: Точка начала луча и размещения элемента в содержащем блоке. Необязательный параметр. Если он указан, перед `<position>` должно стоять ключевое слово `at`. Если параметр опущен, используется значение `offset-position` элемента. Если и его нет, берётся `offset-position: normal`, то есть центр (`50% 50%`) содержащего блока.

## Описание

`ray()` задаёт положение через угол и расстояние от опорной точки (полярные координаты). Это удобно для двумерных пространственных переходов. В отличие от [`translate()`](translate-function.md), которая задаёт точку горизонтальным и вертикальным смещением, `ray()` описывает направление и длину.

Когда `ray()` задана как значение `offset-path`:

-   Элемент сначала ставится так, чтобы точка [`offset-anchor`](offset-anchor.md) совпала с началом смещения. По умолчанию начало берётся из `offset-position`. Если `offset-position` равно `normal` или опущено, элемент оказывается в центре содержащего блока. `offset-position: auto` ставит начало в левый верхний угол (`0 0`).
-   Элемент поворачивается так, чтобы его inline-ось совпала с углом `ray()`. При `0deg` inline-ось становится вертикальной. Поворот сохраняется на всём пути. Чтобы изменить это, используйте [`offset-rotate`](offset-rotate.md). Например, `offset-rotate: 0deg` снимает поворот, заданный `ray()`.

## Спецификации

-   [Motion Path Module Level 1](https://drafts.csswg.org/motion/#funcdef-ray)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.ray"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="container">
    	<div class="box">0</div>
    	<div class="box box1">1</div>
    </div>
    <div class="container">
    	<div class="box">0</div>
    	<div class="box box2">2</div>
    </div>
    <div class="container">
    	<div class="box">0</div>
    	<div class="box box3">3</div>
    </div>
    ```

=== "CSS"

    ```css
    .container {
    	width: 80vw;
    	height: 100px;
    	border: 1px dashed black;
    	margin: 0 0.5em 2em 2em;
    	text-align: center;
    	position: relative;
    }

    .box {
    	display: flex;
    	justify-content: center;
    	align-items: center;
    	width: 50px;
    	height: 50px;
    	background-color: palegreen;
    	border-top: 4px solid black;
    	opacity: 20%;
    }

    .box1 {
    	opacity: 1;
    	offset-path: ray(0deg);
    }

    .box2 {
    	opacity: 1;
    	offset-path: ray(150deg);
    }

    .box3 {
    	opacity: 1;
    	offset-rotate: 0deg;
    	offset-position: 20% 40%;
    	offset-path: ray(150deg);
    }
    ```

`box1` ставится центром в точку `50% 50%` и поворачивается к углу `0deg`. У `box2` угол `150deg`. У `box3` тот же путь, но `offset-rotate: 0deg` сохраняет ориентацию, а начало берётся из `offset-position: 20% 40%`.

## Ссылки

-   Функция [`ray()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/ray) <sup><small>MDN</small></sup>
-   [`offset-path`](offset-path.md)
-   [`offset-distance`](offset-distance.md)
-   [`offset-rotate`](offset-rotate.md)
-   [`offset-position`](offset-position.md)
-   [`offset-anchor`](offset-anchor.md)
