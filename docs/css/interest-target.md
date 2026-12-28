---
description: Псевдокласс :interest-target находит целевой элемент, связанный с инициатором интереса, пока на инициаторе показан интерес. Псевдокласс экспериментальный.
---

# :interest-target

Псевдокласс **`:interest-target`** находит целевой элемент, связанный с инициатором интереса, когда на этом инициаторе показан интерес. Псевдокласс экспериментальный.

## Синтаксис

```css
:interest-target {
	/* ... */
}
```

## Спецификации

-   [Selectors Level 5](https://drafts.csswg.org/selectors-5/#selectordef-interest-target)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.interest-target"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <button interestfor="mytarget">Кнопка</button>
    <p id="mytarget">Абзац</p>
    ```

=== "CSS"

    ```css
    body {
    	margin: 10px;
    }

    button {
    	padding: 5px 10px;
    	border: 1px solid #dddddd;
    	border-radius: 5px;
    	background-color: #eeeeee;
    	cursor: pointer;
    }

    p:interest-target {
    	font-size: 1.5em;
    	font-family: sans-serif;
    	padding: 10px;
    	background-color: hotpink;
    	color: purple;
    }
    ```

Кнопка становится инициатором интереса благодаря атрибуту `interestfor`, значение которого совпадает с `id` абзаца. Стили применяются к абзацу, пока на кнопке показан интерес, например при наведении или фокусе.

## Ссылки

-   Псевдокласс [`:interest-target`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:interest-target) <sup><small>MDN</small></sup>
-   [`:interest-source`](interest-source.md)
