---
description: Свойство stroke-miterlimit ограничивает отношение длины острого угла обводки к толщине обводки и при превышении превращает острый угол в скошенный.
---

# stroke-miterlimit

Свойство **`stroke-miterlimit`** ограничивает отношение длины острого угла (_miter_) к [`stroke-width`](stroke-width.md), когда в углах обведённого пути используется соединение `miter`. Если предел превышен, соединение меняется с `miter` на `bevel`, и угол выглядит обрезанным.

Свойство применяется к SVG-фигурам, образующим углы, и к текстовым элементам. Поскольку оно наследуется, его можно задать, например, на `<g>`. Если свойство задано, оно перекрывает атрибут `stroke-miterlimit` элемента.

## Синтаксис

```css
/* Числовые значения */
stroke-miterlimit: 1;
stroke-miterlimit: 3.1416;

/* Общие значения */
stroke-miterlimit: inherit;
stroke-miterlimit: initial;
stroke-miterlimit: revert;
stroke-miterlimit: revert-layer;
stroke-miterlimit: unset;
```

### Значения

`<number>`

: Любое положительное число, большее или равное `1`; меньшие значения недопустимы. Начальное значение — `4`.

## Описание

Когда два сегмента встречаются под острым углом и для [`stroke-linejoin`](stroke-linejoin.md) задано `miter` или используется значение по умолчанию, острый угол может далеко выйти за толщину линии. Отношение `stroke-miterlimit` задаёт предел, после которого соединение меняется с острого на скошенное.

Отношение длины острого угла (расстояния от внешней вершины до внутреннего угла) к `stroke-width` связано с углом θ между сегментами формулой:

`stroke-miterlimit = miterLength / stroke-width = 1 / sin(θ / 2)`

Например, предел `1.414` превращает острые углы в скошенные при θ меньше 90 градусов, предел `4.0` — примерно при θ меньше 29 градусов, предел `10.0` — примерно при θ меньше 11,5 градуса.

## Спецификации

-   [CSS Fill and Stroke Module Level 3](https://drafts.csswg.org/fill-stroke-3/#stroke-miterlimit)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.stroke-miterlimit"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg viewBox="0 0 39 36" xmlns="http://www.w3.org/2000/svg">
    	<g stroke="black" stroke-width="1" fill="none">
    		<path
    			d="M1,5 l7   ,-3 l7   ,3
    			   m2,0 l3.5 ,-3 l3.5 ,3
    			   m2,0 l2   ,-3 l2   ,3
    			   m2,0 l0.75,-3 l0.75,3
    			   m2,0 l0.5 ,-3 l0.5 ,3" />
    		<path
    			d="M1,12 l7,-3 l7,3 m2,0 l3.5,-3 l3.5,3 m2,0 l2,-3 l2,3 m2,0 l0.75,-3 l0.75,3 m2,0 l0.5,-3 l0.5,3" />
    		<path
    			d="M1,19 l7,-3 l7,3 m2,0 l3.5,-3 l3.5,3 m2,0 l2,-3 l2,3 m2,0 l0.75,-3 l0.75,3 m2,0 l0.5,-3 l0.5,3" />
    		<path
    			d="M1,26 l7,-3 l7,3 m2,0 l3.5,-3 l3.5,3 m2,0 l2,-3 l2,3 m2,0 l0.75,-3 l0.75,3 m2,0 l0.5,-3 l0.5,3" />
    		<path
    			d="M1,33 l7,-3 l7,3 m2,0 l3.5,-3 l3.5,3 m2,0 l2,-3 l2,3 m2,0 l0.75,-3 l0.75,3 m2,0 l0.5,-3 l0.5,3" />
    	</g>
    </svg>
    ```

=== "CSS"

    ```css
    path:nth-child(1) {
    	stroke-miterlimit: 1.1;
    }
    path:nth-child(2) {
    	stroke-miterlimit: 1.4;
    }
    path:nth-child(3) {
    	stroke-miterlimit: 1.9;
    }
    path:nth-child(4) {
    	stroke-miterlimit: 4.2;
    }
    path:nth-child(5) {
    	stroke-miterlimit: 6.1;
    }
    ```

Чем больше значение `stroke-miterlimit`, тем более острые углы сохраняют соединение `miter`.

## Ссылки

-   Свойство [`stroke-miterlimit`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/stroke-miterlimit) <sup><small>MDN</small></sup>
-   [`stroke-linejoin`](stroke-linejoin.md)
-   [`stroke-width`](stroke-width.md)
-   [`stroke`](stroke.md)
