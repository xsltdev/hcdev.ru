---
description: Свойство border-shape задаёт форму рамки элемента с помощью значений basic-shape.
---

# border-shape

Свойство **`border-shape`** задаёт форму рамки элемента с помощью значений `basic-shape`. Свойство экспериментальное.

## Синтаксис

```css
/* Ключевое слово */
border-shape: none;

/* Одно значение <basic-shape> */
border-shape: circle(50%);
border-shape: rect(10px 460px 130px 20px round 20px);
border-shape: shape(
	from 5% 0.5rem,
	arc to 80px 1pt of 10% ccw large rotate 25deg
);

/* Два значения <basic-shape> */
border-shape: circle(50%) ellipse(40% 30%);
border-shape: polygon(0% 0%, 0% 100%, 100% 0%)
	polygon(10% 10%, 10% 70%, 70% 10%);

/* <basic-shape> и <geometry-box> */
border-shape: circle(50%) border-box ellipse(40% 30%) view-box;
border-shape: rect(5px 198px 189px 0px round 20px) view-box circle(50%);

/* Общие значения */
border-shape: inherit;
border-shape: initial;
border-shape: revert;
border-shape: revert-layer;
border-shape: unset;
```

### Значения

`none`

: Форма рамки не задана. Это начальное значение.

`<basic-shape>`

: Форма рамки задаётся одной из функций `<basic-shape>`.

`<geometry-box>`

: Опорный блок, относительно которого рисуется форма. Если он не указан:

-   при одной фигуре используется `half-border-box`: рамка рисуется поверх контура, а контур проходит по её центру;
-   при двух фигурах первая (внешняя) использует `border-box`, вторая (внутренняя) — `padding-box`. Рамка занимает область между двумя фигурами.

## Описание

Свойство позволяет создавать контейнеры точной формы, например речевые пузыри, без обходных приёмов. Рамка и `box-shadow` следуют заданной форме.

Поддерживаемые функции фигур:

-   `inset()`, `rect()` и `xywh()` — разные способы задать прямоугольник;
-   `circle()` — круг;
-   `ellipse()` — эллипс;
-   `path()` — произвольная фигура в синтаксисе SVG-пути. Путь принимает только пиксели и одну строку, поэтому пользовательские свойства через `var()` в него не подставить. Предпочтительнее `shape()`;
-   `polygon()` — многоугольник по координатам вершин. Для плавных кривых лучше `shape()`;
-   `shape()` — произвольная фигура с синтаксисом, более близким к CSS.

После каждой фигуры можно указать `<geometry-box>`.

Если задана одна фигура, рамка рисуется как обводка вокруг неё — это режим обводки. Если заданы две фигуры, первая задаёт внешнюю границу, вторая — внутреннюю, а цвет рамки заполняет область между ними — это режим заливки. Внутренняя фигура не должна быть больше внешней.

`border-shape` даёт только визуальный эффект: раскладка по-прежнему считается по прямоугольному блоку, поток содержимого не меняется. Содержимое и фон обрезаются формой (в режиме заливки — внутренней фигурой).

Не все свойства рамки применяются к фигуре:

-   `border-color` применяется. Если у сторон разные цвета, браузер берёт цвет первой стороны в порядке: block start, inline start, block end, inline end;
-   `border-image` не применяется;
-   `border-style` не применяется: все рамки рисуются как `solid`;
-   в режиме обводки `border-width` применяется к фигуре; при разных ширинах выбирается ширина той же первой стороны. В режиме заливки ширина рамки определяется разницей площадей фигур, но `border-width` всё ещё влияет на размер опорных блоков.

Свойства [`border-radius`](border-radius.md) и [`corner-shape`](corner-shape.md) несовместимы с `border-shape`. Если задан `border-shape`, радиус игнорируется, поэтому `corner-shape` тоже не действует.

В отличие от [`clip-path`](clip-path.md), который скрывает всё за пределами фигуры, `border-shape` меняет отрисовку элемента так, что он оказывается внутри фигуры. Поэтому `box-shadow` и `outline` следуют форме, а `overflow` по-прежнему управляет отображением содержимого.

Если фигура больше фона, между фоном и рамкой может появиться зазор. Рекомендуемый приём — задать опорный блок `content-box` и заполнить зазоры через `padding`.

## Спецификации

-   [CSS Borders and Box Decorations Module Level 4](https://drafts.csswg.org/css-borders-4/#border-shape)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.border-shape"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p>Круг</p>
    ```

=== "CSS"

    ```css
    p {
    	box-sizing: border-box;
    	width: fit-content;
    	aspect-ratio: 1/1;
    	padding: 40px 50px;
    	background-color: chartreuse;
    	border: 15px solid black;
    	box-shadow: 5px 5px 10px rgb(0 0 0 / 0.5);
    	border-shape: circle(50%);
    	display: flex;
    	align-items: center;
    	font-size: 1.6rem;
    }
    ```

Рамка и тень следуют круглой форме.

## Ссылки

-   Свойство [`border-shape`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/border-shape) <sup><small>MDN</small></sup>
-   [`border-radius`](border-radius.md)
-   [`corner-shape`](corner-shape.md)
-   [`clip-path`](clip-path.md)
