---
description: Функция sibling-index() возвращает целое число — позицию элемента среди соседних, начиная с 1.
---

# sibling-index()

Функция **`sibling-index()`** возвращает целое число — позицию текущего элемента среди всех соседних элементов. Первый потомок даёт `1`, последний — длину `Element.children`.

!!!note "Примечание"

	Как и псевдокласс [`:nth-child()`](nth-child.md), `sibling-index()` считает с `1`, а не с `0`.

!!!note "Примечание"

	Функция `counter()` даёт похожий результат, но возвращает `<string>`, что удобнее для генерируемого содержимого. `sibling-index()` возвращает `<integer>`, который можно использовать в вычислениях.

## Синтаксис

```css
sibling-index()
```

### Значения

Функция `sibling-index()` не принимает параметров.

### Возвращаемое значение

Целое число: позиция текущего элемента в порядке соседних элементов DOM.

## Спецификации

-   [CSS Values and Units Module Level 5](https://drafts.csswg.org/css-values-5/#funcdef-sibling-index)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.sibling-index"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <ul>
    	<li>Один</li>
    	<li>Два</li>
    	<li>Три</li>
    	<li>Четыре</li>
    </ul>
    ```

=== "CSS"

    ```css
    li {
    	width: calc(sibling-index() * 50px);
    	background-color: #ffaaaa;
    }
    ```

Ширина каждого [`<li>`](../html/li.md) увеличивается на `50px` относительно предыдущего.

Последовательная анимация:

```css
li {
	animation-name: fade-in;
	animation-duration: 1s;
	animation-iteration-count: 1;
	animation-timing-function: linear;
	animation-fill-mode: backwards;
	animation-delay: calc(1s * sibling-index());
}

@keyframes fade-in {
	from {
		opacity: 0;
	}
	to {
		opacity: 1;
	}
}
```

## Ссылки

-   Функция [`sibling-index()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/sibling-index) <sup><small>MDN</small></sup>
-   [`sibling-count()`](sibling-count.md)
-   [`:nth-child()`](nth-child.md)
-   [`calc()`](calc.md)
-   [`animation-delay`](animation-delay.md)
