---
description: Функция sibling-count() возвращает целое число — количество соседних элементов, включая сам элемент.
---

# sibling-count()

Функция **`sibling-count()`** возвращает целое число — общее количество соседних DOM-элементов (прямых потомков родителя) у элемента, на котором она используется, включая сам элемент.

!!!note "Примечание"

	Функция `counter()` даёт похожий результат, но возвращает `<string>`, что удобнее для генерируемого содержимого. `sibling-count()` возвращает `<integer>`, который можно использовать в вычислениях.

## Синтаксис

```css
sibling-count()
```

### Значения

Функция `sibling-count()` не принимает параметров.

### Возвращаемое значение

Целое число: общее количество соседних DOM-элементов, включая сам элемент.

## Спецификации

-   [CSS Values and Units Module Level 5](https://drafts.csswg.org/css-values-5/#funcdef-sibling-count)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.sibling-count"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <ul>
    	<li>Один</li>
    	<li>Два</li>
    	<li>Три</li>
    	<li>Четыре</li>
    	<li>Пять</li>
    </ul>
    ```

=== "CSS"

    ```css
    ul {
    	list-style-type: none;
    	padding: 0;
    	margin: 0;
    	text-align: center;
    	display: flex;
    }

    li {
    	width: calc(100% / sibling-count());
    }

    li:nth-of-type(odd) {
    	background-color: rgb(0 0 0 / 0.05);
    }
    ```

Ширина каждого пункта списка делится на число прямых потомков, поэтому каждый элемент занимает свою колонку.

## Ссылки

-   Функция [`sibling-count()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/sibling-count) <sup><small>MDN</small></sup>
-   [`sibling-index()`](sibling-index.md)
-   [`calc()`](calc.md)
