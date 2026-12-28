---
description: Псевдокласс :interest-source находит элемент-инициатор интереса, пока на нём показан интерес. Псевдокласс экспериментальный.
---

# :interest-source

Псевдокласс **`:interest-source`** находит элемент-инициатор интереса, когда на нём показан интерес. Псевдокласс экспериментальный.

## Синтаксис

```css
:interest-source {
	/* ... */
}
```

## Спецификации

-   [Selectors Level 5](https://drafts.csswg.org/selectors-5/#selectordef-interest-source)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.interest-source"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <button interestfor="mypopover">Кнопка</button>
    <p id="mypopover" popover>Всплывающая подсказка</p>
    ```

=== "CSS"

    ```css
    button {
    	margin: 10px;
    	padding: 5px 10px;
    	border: 1px solid #dddddd;
    	border-radius: 5px;
    	font-size: 1.5em;
    	background-color: #eeeeee;
    	cursor: pointer;
    }

    button:interest-source {
    	background-color: hotpink;
    	color: purple;
    }
    ```

Кнопка становится инициатором интереса благодаря атрибуту `interestfor`, значение которого совпадает с `id` абзаца. Абзац превращён во всплывающий элемент атрибутом `popover` и изначально скрыт. Цвета `hotpink` и `purple` применяются к кнопке только пока на ней показан интерес, например при наведении или фокусе.

## Ссылки

-   Псевдокласс [`:interest-source`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:interest-source) <sup><small>MDN</small></sup>
-   [`:interest-target`](interest-target.md)
-   [`:popover-open`](popover-open.md)
