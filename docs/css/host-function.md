---
description: Функциональный псевдокласс :host() находит хост shadow DOM, только если переданный селектор совпадает с этим хостом.
---

# :host()

Функциональный псевдокласс **`:host()`** находит хост shadow DOM, внутри которого используется этот CSS, то есть позволяет выбрать пользовательский элемент изнутри его теневого дерева, но только если селектор в аргументе совпадает с хостом. Вне shadow DOM **`:host()`** не действует.

Обычный приём — повесить класс только на часть экземпляров пользовательского элемента и передать селектор этого класса в функцию. Селектор потомка здесь не подходит, если нужно выбрать только экземпляры внутри определённого предка: для этого служит [`:host-context()`](host-context.md).

!!!note "Примечание"

	В отличие от [`:is()`](is.md) и [`:not()`](not.md), которые принимают список селекторов, `:host()` принимает один составной селектор. Кроме того, `:is()` и `:not()` учитывают только специфичность аргумента, а специфичность `:host()` складывается из специфичности псевдокласса и специфичности аргумента.

```css
/* Находит хост shadow root, только если он совпадает с аргументом */
:host(.special-custom-element) {
	font-weight: bold;
}
```

## Синтаксис

```css
:host(<compound-selector>) {
	/* ... */
}
```

### Значения

`<compound-selector>`

: Составной селектор, который должен совпасть с хостом shadow DOM.

## Спецификации

-   [CSS Shadow Module Level 1](https://drafts.csswg.org/css-shadow/#host-selector)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.hostfunction"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <h1>
    	Селекторы хоста <a href="#"><context-span>пример</context-span></a>
    </h1>
    <footer>
    	<context-span class="footer">подвал</context-span>
    </footer>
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

Правило `:host(.footer) { color: red; }` оформляет экземпляры `<context-span>`, у которых задан класс `footer`. В примере так выделяются экземпляры внутри `<footer>`.

## Ссылки

-   Псевдокласс [`:host()`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:host_function) <sup><small>MDN</small></sup>
-   [`:host`](host.md)
-   [`:host-context()`](host-context.md)
-   [`:state()`](state.md)
