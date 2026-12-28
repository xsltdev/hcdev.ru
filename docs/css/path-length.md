---
description: Экспериментальное свойство path-length задаёт полную длину пути в пользовательских единицах и масштабирует связанные с путём вычисления.
---

# path-length

Экспериментальное свойство **`path-length`** задаёт полную длину пути в пользовательских единицах. Все вычисления, связанные с путём, затем масштабируются отношением `path-length` к вычисленной длине пути. Это касается текстовых путей, путей анимации и различных операций обводки.

Свойство `path-length` применяется только к элементам `<circle>`, `<ellipse>`, `<line>`, `<path>`, `<polygon>`, `<polyline>` и `<rect>`, вложенным в `<svg>`.

!!!note "Примечание"

	Если свойство `path-length` задано, оно перекрывает SVG-атрибут `pathLength` элемента. На другие SVG-, HTML-элементы и псевдоэлементы свойство не действует.

## Синтаксис

```css
/* Ключевое слово */
path-length: none;

/* Значения <length> */
path-length: 0;
path-length: 70px;
path-length: 500px;

/* Общие значения */
path-length: inherit;
path-length: initial;
path-length: revert;
path-length: revert-layer;
path-length: unset;
```

### Значения

`none`

: Авторская длина пути не задана, и для всех вычислений используется длина, которую вычислил пользовательский агент.

`<length>`

: Неотрицательная длина, задающая авторскую полную длину пути.

## Спецификации

-   [Scalable Vector Graphics (SVG) 2](https://w3c.github.io/svgwg/svg2-draft/paths.html#PathLengthProperty)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.path-length"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <svg viewBox="0 0 600 200">
    	<path
    		d="M 30 100 C 150 20, 250 180, 380 100 S 520 20, 570 100"
    		fill="none"
    		stroke="#D85A30"
    		stroke-width="4"
    		stroke-dasharray="24 24"></path>
    </svg>
    ```

=== "CSS"

    ```css
    path {
    	path-length: 500px;
    }
    ```

Большое значение `path-length` делает штрихи меньше и чаще.

## Ссылки

-   Свойство [`path-length`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/path-length) <sup><small>MDN</small></sup>
