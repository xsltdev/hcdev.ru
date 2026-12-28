---
description: Псевдокласс :host находит хост shadow DOM, внутри которого используется этот CSS, то есть позволяет выбрать пользовательский элемент изнутри его теневого дерева.
---

# :host

Псевдокласс **`:host`** находит хост shadow DOM, внутри которого используется этот CSS. Иными словами, он позволяет выбрать пользовательский элемент изнутри его теневого дерева.

!!!note "Примечание"

	Вне shadow DOM псевдокласс не действует.

```css
/* Находит хост shadow root */
:host {
	font-weight: bold;
}
```

## Синтаксис

```css
:host {
	/* ... */
}
```

## Спецификации

-   [CSS Shadow Module Level 1](https://drafts.csswg.org/css-shadow/#host-selector)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.host"></bndby-browser-compat>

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
    			":host-context(article, aside) { color: gray; }" +
    			":host(.footer) { color: red; }" +
    			":host { background: rgb(0 0 0 / 10%); padding: 2px 5px; }";
    	}
    }

    customElements.define("context-span", ContextSpan);
    ```

Правило `:host { background: rgb(0 0 0 / 10%); padding: 2px 5px; }` оформляет все экземпляры `<context-span>` в документе: в этом примере хостом shadow DOM является сам пользовательский элемент.

## Ссылки

-   Псевдокласс [`:host`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:host) <sup><small>MDN</small></sup>
-   [`:host()`](host-function.md)
-   [`:host-context()`](host-context.md)
-   [`::slotted()`](slotted.md)
-   [`:state()`](state.md)
