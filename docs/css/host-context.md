---
description: Функциональный псевдокласс :host-context() оформляет содержимое shadow DOM в зависимости от селектора хоста и его предков. Псевдокласс устарел.
---

# :host-context()

Функциональный псевдокласс **`:host-context()`** позволяет по-разному оформлять элементы внутри shadow DOM в зависимости от селектора хоста теневого дерева и его предков в DOM. Псевдокласс устарел.

Обычно элементы внутри shadow DOM изолированы от внешнего DOM. `:host-context()` позволяет «выглянуть» наружу и проверить, совпадает ли какой-либо предок с заданным селектором. Например, можно сменить цвет текста внутри shadow root, когда у [`<body>`](../html/body.md) появляется класс `.dark-theme`.

Селектор проходит через все границы shadow DOM: он ищет совпадение у самого хоста, у его предков и в предковых деревьях вплоть до корня документа.

Чтобы ограничить выбор самим хостом, используйте [`:host`](host.md) или [`:host()`](host-function.md).

!!!note "Примечание"

	Вне shadow DOM псевдокласс не действует.

Специфичность `:host-context()` равна специфичности псевдокласса плюс специфичность селектора, переданного в аргументе.

```css
/* Находит хост shadow root, только если он является потомком аргумента */
:host-context(h1) {
	font-weight: bold;
}

p {
	color: black;
}

:host-context(body.dark-theme) p {
	color: white;
}
```

## Синтаксис

```css
:host-context(<compound-selector>) {
	/* ... */
}
```

### Значения

`<compound-selector>`

: Составной селектор, с которым должен совпасть хост или один из его предков.

## Спецификации

-   [CSS Shadow Module Level 1](https://drafts.csswg.org/css-shadow/#host-selector)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.host-context"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <h1>
    	Селекторы хоста <a href="#"><context-span>пример</context-span></a>
    </h1>
    ```

=== "JavaScript"

    ```js
    class ContextSpan extends HTMLElement {
    	constructor() {
    		super();
    		const style = document.createElement("style");
    		const span = document.createElement("span");
    		span.textContent = this.textContent;

    		const shadowRoot = this.attachShadow({ mode: "open" });
    		shadowRoot.appendChild(style);
    		shadowRoot.appendChild(span);

    		style.textContent =
    			"span:hover { text-decoration: underline; }" +
    			":host-context(h1) { font-style: italic; }" +
    			':host-context(h1)::after { content: " — без ссылок в заголовках!" }' +
    			":host(.footer) { color: red; }" +
    			":host { background: rgb(0 0 0 / 10%); padding: 2px 5px; }";
    	}
    }

    customElements.define("context-span", ContextSpan);
    ```

Правила `:host-context(h1)` оформляют экземпляр `<context-span>` внутри [`<h1>`](../html/h1.md): текст становится курсивом, а после него появляется пояснение.

## Ссылки

-   Псевдокласс [`:host-context()`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:host-context) <sup><small>MDN</small></sup>
-   [`:host`](host.md)
-   [`:host()`](host-function.md)
-   [`:state()`](state.md)
-   [`::slotted()`](slotted.md)
-   [`<template>`](../html/template.md)
