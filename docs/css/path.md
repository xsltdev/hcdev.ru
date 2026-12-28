---
description: Функция path() принимает строку SVG-пути и задаёт фигуру для clip-path, offset-path и атрибута d.
---

# path()

Функция **`path()`** принимает строку SVG-пути и используется в модулях CSS Shapes и CSS Motion Path, чтобы нарисовать фигуру. `path()` — значение типа `<basic-shape>`. Её можно применять в свойствах [`offset-path`](offset-path.md) и [`clip-path`](clip-path.md), а также в SVG-атрибуте `d`.

У `path()` есть ограничения. Путь задаётся одной строкой, поэтому его нельзя собрать из переменных [`var()`](var.md). Все длины в пути неявно считаются пикселями (`px`); другие единицы использовать нельзя. Функция [`shape()`](shape.md) даёт больше гибкости.

## Синтаксис

```css
path("M 10 80 C 40 10, 65 10, 95 80 S 150 150, 180 80")

/* Только в clip-path */
path(evenodd, "M 10 80 C 40 10, 65 10, 95 80 S 150 150, 180 80")
```

### Значения

`<fill-rule>`

: Определяет, какие части пути считаются внутренними. Возможные значения:

    -   `nonzero`: точка считается внутренней, если луч из неё пересекает больше сегментов слева направо, чем справа налево, и счётчик не равен нулю. Это значение по умолчанию, если `<fill-rule>` опущено.
    -   `evenodd`: точка считается внутренней, если луч пересекает нечётное число сегментов пути.

!!!warning "Предупреждение"

	`<fill-rule>` не поддерживается в `offset-path`: такое значение делает свойство недействительным.

`string`

: Строка в кавычках с данными SVG-пути. Команды пути неявно используют пиксели. Пустой путь считается недействительным.

### Возвращаемое значение

Значение типа `<basic-shape>`.

## Спецификации

-   [CSS Shapes Module Level 1](https://drafts.csswg.org/css-shapes/#funcdef-basic-shape-path)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.basic-shape.path"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div id="path">
    	<div id="ball"></div>
    </div>
    <button>animate</button>
    ```

=== "CSS"

    ```css
    #path {
    	margin: 40px;
    	width: 400px;
    	height: 200px;
    	background: radial-gradient(at 50% 0%, transparent 70%, grey 70%, grey 100%);
    }

    #ball {
    	width: 30px;
    	height: 30px;
    	background-color: red;
    	border-radius: 50%;
    	offset-path: path("M 15 15 A 6 5.5 10 0 0 385 15");
    }
    ```

=== "JavaScript"

    ```js
    const btn = document.querySelector("button");
    const ball = document.getElementById("ball");

    btn.addEventListener("click", () => {
    	btn.setAttribute("disabled", true);
    	setTimeout(() => btn.removeAttribute("disabled"), 6000);

    	ball.animate(
    		{ offsetDistance: [0, "100%"] },
    		{
    			duration: 1500,
    			iterations: 4,
    			easing: "cubic-bezier(.667,0.01,.333,.99)",
    			direction: "alternate",
    		},
    	);
    });
    ```

`path()` также может менять SVG-атрибут `d`. Символ «V» перевернётся по вертикали при наведении, если браузер поддерживает `d` как CSS-свойство:

```html
<svg id="svg_css_ex1" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
	<path fill="none" stroke="red" d="M20,20 L50,80 L80,20" />
</svg>
```

```css
#svg_css_ex1:hover path {
	d: path("M20,80 L50,20 L80,80");
}
```

## Ссылки

-   Функция [`path()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/basic-shape/path) <sup><small>MDN</small></sup>
-   [`shape()`](shape.md)
-   [`clip-path`](clip-path.md)
-   [`offset-path`](offset-path.md)
-   [`shape-outside`](shape-outside.md)
