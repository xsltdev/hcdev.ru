---
description: Псевдокласс :popover-open находит элемент с атрибутом popover, который сейчас показан.
---

# :popover-open

Псевдокласс **`:popover-open`** находит элемент с атрибутом `popover`, который находится в состоянии показа. С его помощью можно оформлять всплывающие элементы только тогда, когда они видны.

## Синтаксис

```css
:popover-open {
	/* ... */
}
```

## Спецификации

-   [HTML Living Standard](https://html.spec.whatwg.org/multipage/semantics-other.html#selector-popover-open)
-   [Selectors Level 4](https://drafts.csswg.org/selectors/#selectordef-popover-open)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.popover-open"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <button popovertarget="mypopover">Показать</button>
    <div id="mypopover" popover>Содержимое всплывающего элемента</div>
    ```

=== "CSS"

    ```css
    [popover] {
    	position: fixed;
    	inset: 0;
    	width: fit-content;
    	height: fit-content;
    	margin: auto;
    	border: solid;
    	padding: 0.25em;
    	overflow: auto;
    	color: CanvasText;
    	background-color: Canvas;
    }

    :popover-open {
    	width: 200px;
    	height: 100px;
    	position: absolute;
    	inset: unset;
    	bottom: 5px;
    	right: 5px;
    	margin: 0;
    }
    ```

По умолчанию всплывающий элемент появляется в центре области просмотра. Правило `:popover-open` переопределяет это оформление и помещает показанный элемент в правый нижний угол.

## Ссылки

-   Псевдокласс [`:popover-open`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:popover-open) <sup><small>MDN</small></sup>
-   [`:open`](open.md)
