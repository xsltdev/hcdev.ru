---
description: Функция shape() задаёт фигуру для border-shape, clip-path и offset-path через начальную точку и команды пути.
---

# shape()

Функция **`shape()`** задаёт фигуру для свойств `border-shape`, [`clip-path`](clip-path.md) и [`offset-path`](offset-path.md). Она сочетает начальную точку с последовательностью команд, которые описывают путь. `shape()` входит в тип `<basic-shape>`.

## Синтаксис

```css
/* <fill-rule> */
clip-path: shape(nonzero from 0 0, line to 10px 10px);

/* <move-command>, <line-command> и close */
offset-path: shape(from 10px 10px, move by 10px 5px, line by 20px 40%, close);

/* <hvline-command> */
offset-path: shape(from 10px 10px, hline by 50px, vline to 5rem);

/* <curve-command> */
offset-path: shape(
	from 10px 10px,
	curve to 80px 80px with 160px 1px / 20% 16px
);

/* <smooth-command> */
offset-path: shape(from 10px 10px, smooth to 100px 50pt);

/* <arc-command> */
offset-path: shape(
	from 5% 0.5rem,
	arc to 80px 1pt of 10% ccw large rotate 25deg
);
```

### Значения

`<fill-rule>`

: Как заполняются перекрывающиеся области. `nonzero` — значение по умолчанию: точка внутри, если луч пересекает больше сегментов слева направо, чем справа налево. `evenodd` — точка внутри, если луч пересекает нечётное число сегментов.

!!!warning "Предупреждение"

	`<fill-rule>` не поддерживается в `offset-path`: такое значение делает свойство недействительным.

`from <coordinate-pair>`

: Начальная точка первой команды как пара координат от левого верхнего угла опорного блока. Координаты — `<length-percentage>` через пробел: смещение слева и сверху. Проценты считаются от ширины и высоты опорного блока. После параметра ставится запятая.

`<shape-command>`

: Одна или несколько команд через запятую: `move`, `line`, `hline`/`vline`, `curve`, `smooth`, `arc` и `close`. Начало каждой команды — конец предыдущей.

#### Команды фигуры

Большинство команд — ключевое слово (`move`, `line` и т. д.), затем `by` или `to` и координаты.

-   `by`: координаты относительно начала команды.
-   `to`: координаты относительно левого верхнего угла опорного блока.

`move [by | to] <coordinate-pair>`

: Перемещает текущую точку, ничего не рисуя. Если команда идёт после `close`, она задаёт начало следующей фигуры или подпути.

`line [by | to] <coordinate-pair>`

: Прямая от начала команды к конечной точке.

`[hline | vline] [by | to] <length-percentage>`

: Горизонтальная (`hline`) или вертикальная (`vline`) прямая.

`curve [by | to] <end-point> with <control-point> [/ <control-point>]`

: Кривая Безье. Одна контрольная точка даёт квадратичную кривую, две — кубическую. Контрольные точки можно задать относительно `start`, `end` или `origin`. Если ключевые слова относительной точки не указаны, по умолчанию используется `start`.

`smooth [by | to] <end-point> [with <control-point>]`

: Гладкая кривая Безье. Без `with` строится гладкая квадратичная кривая по предыдущей контрольной точке. С `with` — гладкая кубическая.

`arc [by | to] <coordinate-pair> of <length-percentage> [<length-percentage>] [<arc-sweep> | <arc-size> | rotate <angle>]`

: Эллиптическая дуга. `of` задаёт радиусы. `cw`/`ccw` выбирают направление (по умолчанию `ccw`), `large`/`small` — большую или малую дугу (по умолчанию `small`), `rotate <angle>` поворачивает эллипс (по умолчанию `0deg`). Один радиус даёт окружность. Нулевой радиус эквивалентен прямой. Отрицательный радиус берётся по модулю.

`close`

: Прямая от текущей точки к первой точке из `from`. Чтобы закрыть фигуру без линии, перед `close` поставьте `move` в исходные координаты.

## Описание

`shape()` похожа на [`path()`](path.md): параметр `<fill-rule>` работает так же, а команды опираются на MoveTo, LineTo и ClosePath. При этом `shape()` использует обычный синтаксис CSS, поддерживает проценты, `rem` и `em`, а также математические функции вроде [`calc()`](calc.md), [`max()`](max.md) и [`abs()`](abs.md). `path()` задаёт фигуру одной строкой и ограничивает единицы пикселями.

## Спецификации

-   [CSS Shapes Module Level 2](https://drafts.csswg.org/css-shapes-2/#shape-function)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.basic-shape.shape"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="container">
    	<div class="shape shape1"></div>
    </div>
    <div class="container">
    	<div class="shape shape2"></div>
    </div>
    ```

=== "CSS"

    ```css
    .container {
    	position: relative;
    	display: inline-block;
    	width: 200px;
    	height: 200px;
    	margin: 20px;
    	background-color: lightgray;
    }

    .shape {
    	width: 100%;
    	height: 100%;
    	background: #2bc4a2;
    	position: absolute;
    }

    .shape1 {
    	clip-path: shape(from 0% 0%, line to 100% 0%, line to 50% 100%, close);
    }

    .shape2 {
    	clip-path: shape(
    		from 20px 70px,
    		arc to 100px 70px of 1% cw,
    		arc to 180px 70px of 1% cw,
    		curve to 100px 190px with 180px 130px,
    		curve to 20px 70px with 20px 130px,
    		close,
    		move to 150px 150px,
    		hline by 40px,
    		vline by 40px,
    		hline by -40px,
    		close
    	);
    }
    ```

Первая фигура — треугольник из прямых. Вторая сочетает дуги, кривые и прямоугольник, добавленный после `close`.

## Ссылки

-   Функция [`shape()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/basic-shape/shape) <sup><small>MDN</small></sup>
-   [`path()`](path.md)
-   [`clip-path`](clip-path.md)
-   [`offset-path`](offset-path.md)
