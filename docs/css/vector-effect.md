---
description: Свойство vector-effect отключает отдельные эффекты преобразований в SVG, например сохраняет толщину обводки при масштабировании.
---

# vector-effect

Свойство **`vector-effect`** отключает отдельные эффекты преобразований в SVG: например, дорога на карте может сохранять одну и ту же толщину при любом масштабе карты, а ключ диаграммы — положение и размер независимо от других преобразований. Свойство можно использовать только с SVG-элементами, которые принимают атрибут `vector-effect`. Если свойство задано, оно перекрывает атрибут `vector-effect` элемента.

## Синтаксис

```css
/* Ключевые слова */
vector-effect: none;
vector-effect: non-scaling-stroke;

/* Общие значения */
vector-effect: inherit;
vector-effect: initial;
vector-effect: revert;
vector-effect: revert-layer;
vector-effect: unset;
```

### Значения

`none`

: К элементу не применяются векторные эффекты, поэтому преобразования действуют на него как обычно.

`non-scaling-stroke`

: Толщина отрисованной обводки элемента физически равна заданной толщине обводки, даже если элемент увеличен или уменьшен преобразованиями самого элемента или его системы координат. Это верно и при масштабировании преобразованиями, и при физическом изменении размера всего изображения.

!!!note "Примечание"

	Спецификация определяет ещё три значения: `non-scaling-size`, `non-rotation` и `fixed-position`. У них нет реализаций, и они считаются находящимися под угрозой исключения.

## Спецификации

-   [Scalable Vector Graphics (SVG) 2](https://w3c.github.io/svgwg/svg2-draft/coords.html#VectorEffectProperty)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.vector-effect"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 100">
    	<g
    		transform="scale(2.3) rotate(23)"
    		transform-origin="100 50"
    		stroke-width="3"
    		stroke="orange"
    		fill="#ddeeff88">
    		<rect x=" 60" y="20" width="30" height="60" />
    		<rect x="110" y="20" width="30" height="60" class="thinned" />
    	</g>
    </svg>
    ```

=== "CSS"

    ```css
    svg {
    	width: 500px;
    }

    svg rect.thinned {
    	vector-effect: non-scaling-stroke;
    }
    ```

Первый прямоугольник получает видимую толщину обводки примерно `17`, а второй сохраняет толщину `3`, хотя оба масштабированы одинаково.

## Ссылки

-   Свойство [`vector-effect`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/vector-effect) <sup><small>MDN</small></sup>
-   [`stroke`](stroke.md)
-   [`stroke-width`](stroke-width.md)
