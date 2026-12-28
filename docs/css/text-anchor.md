---
description: Свойство text-anchor выравнивает строку SVG-текста относительно якорной точки, заданной атрибутами x и y.
---

# text-anchor

Свойство **`text-anchor`** выравнивает блок со строкой текста, область переноса которой определяется свойством [`inline-size`](inline-size.md), относительно якорной точки элемента. Якорная точка задаётся атрибутами `x` и `y` (или `dx` и `dy`). Если свойство задано, оно перекрывает атрибут `text-anchor` элемента.

Каждый фрагмент текста внутри элемента выравнивается независимо, поэтому у многострочного элемента `<text>` каждая строка выравнивается согласно значению `text-anchor`. Свойство действует только на SVG-элементы `<text>`, `<textPath>` и `<tspan>`. К автоматически перенесённому тексту `text-anchor` не применяется; для него используйте [`text-align`](text-align.md).

## Синтаксис

```css
text-anchor: start;
text-anchor: middle;
text-anchor: end;

/* Общие значения */
text-anchor: inherit;
text-anchor: initial;
text-anchor: revert;
text-anchor: revert-layer;
text-anchor: unset;
```

### Значения

`start`

: Выравнивает текст так, чтобы начало строки в строчном направлении совпадало с якорной точкой. Выравнивание зависит от направления письма: например, при письме справа налево и сверху вниз текст окажется слева от якорной точки. Если строчное направление вертикальное, как во многих азиатских языках, с якорной точкой совпадает верхний край текста.

`middle`

: Выравнивает текст так, чтобы середина строчного блока строки совпадала с якорной точкой.

`end`

: Выравнивает текст так, чтобы конец строки в строчном направлении совпадал с якорной точкой. Выравнивание зависит от направления письма: например, при письме справа налево и сверху вниз текст окажется справа от якорной точки. Если строчное направление вертикальное, как во многих азиатских языках, с якорной точкой совпадает нижний край текста.

## Спецификации

-   [Scalable Vector Graphics (SVG) 2](https://w3c.github.io/svgwg/svg2-draft/text.html#TextAnchorProperty)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.text-anchor"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg
    	viewBox="0 0 200 150"
    	height="150"
    	width="200"
    	xmlns="http://www.w3.org/2000/svg">
    	<line
    		x1="100"
    		y1="0"
    		x2="100"
    		y2="150"
    		stroke="red"
    		stroke-dasharray="10,5" />
    	<text x="100" y="40">Anchored</text>
    	<text x="100" y="80">Anchored</text>
    	<text x="100" y="120">Anchored</text>
    </svg>
    ```

=== "CSS"

    ```css
    text {
    	font-size: 24px;
    }

    text:nth-of-type(1) {
    	text-anchor: start;
    }
    text:nth-of-type(2) {
    	text-anchor: middle;
    }
    text:nth-of-type(3) {
    	text-anchor: end;
    }
    ```

Три элемента `<text>` имеют одну и ту же координату `x`, но разные значения `text-anchor`. Красная пунктирная линия отмечает положение якорных точек по оси X.

## Ссылки

-   Свойство [`text-anchor`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-anchor) <sup><small>MDN</small></sup>
-   [`dominant-baseline`](dominant-baseline.md)
-   [`text-align`](text-align.md)
-   [`inline-size`](inline-size.md)
