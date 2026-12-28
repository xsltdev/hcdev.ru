---
description: Свойство d задаёт путь, который рисует SVG-элемент path, и перекрывает одноимённый атрибут элемента.
---

# d

Свойство **`d`** задаёт путь, который рисует SVG-элемент `<path>`. Если свойство задано, оно перекрывает атрибут `d` этого элемента.

!!!note "Примечание"

	Свойство `d` применяется только к элементам `<path>`, вложенным в `<svg>`. На другие SVG-элементы, HTML-элементы и псевдоэлементы оно не действует.

## Синтаксис

```css
/* Значение по умолчанию */
d: none;

/* Базовое использование */
d: path("m 5,5 h 35 L 20,30 z");
d: path("M 0,25 l 50,150 l 200,50 z");
d: path("M 10,5 l 90,0 -80,80 0,-60 80,80 -90,0 z");

/* Общие значения */
d: inherit;
d: initial;
d: revert;
d: revert-layer;
d: unset;
```

### Значения

Значение — это функция `path()` с одним параметром `<string>` либо ключевое слово `none`:

`none`

: Путь не рисуется.

`path(<string>)`

: Функция `path()` со строкой данных в кавычках. Строка описывает SVG-путь. Команды пути неявно используют пиксели. Пустой путь считается недопустимым.

## Спецификации

-   [Scalable Vector Graphics (SVG) 2](https://w3c.github.io/svgwg/svg2-draft/paths.html#TheDProperty)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.d"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg>
    	<path d="m 5,5 h 90 v 90 h -90 v -90 z" />
    	<path d="m 5,5 h 90 v 90 h -90 v -90 z" />
    </svg>
    ```

=== "CSS"

    ```css
    svg {
    	border: 1px solid;
    }

    path {
    	fill: #ff333388;
    	stroke: black;
    }

    path:last-of-type {
    	d: path(
    		"M10,30 A20,20 0,0,1 50,30 A20,20 0,0,1 90,30 Q90,60 50,90 Q10,60 10,30 z"
    	);
    }
    ```

Оба пути в разметке задают квадрат. CSS-свойство `d` перекрывает атрибут только у последнего `<path>`, поэтому он рисуется как сердце.

## Ссылки

-   Свойство [`d`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/d) <sup><small>MDN</small></sup>
-   [`fill`](fill.md)
-   [`path()`](path.md)
