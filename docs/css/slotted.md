---
description: Псевдоэлемент ::slotted() представляет любой элемент, помещённый в слот внутри HTML-шаблона.
---

# ::slotted()

Псевдоэлемент **`::slotted()`** представляет любой элемент, помещённый в слот внутри HTML-шаблона.

Он работает только в CSS внутри shadow DOM. Селектор не находит текстовый узел, помещённый в слот: он выбирает только настоящие элементы.

```css
/* Любой элемент, помещённый в слот */
::slotted(*) {
	font-weight: bold;
}

/* Любой <span>, помещённый в слот */
::slotted(span) {
	font-weight: bold;
}
```

## Синтаксис

```css
::slotted(<compound-selector>) {
	/* ... */
}
```

### Значения

`<compound-selector>`

: Составной селектор, которому должен соответствовать элемент, помещённый в слот.

## Спецификации

-   [CSS Shadow Module Level 1](https://drafts.csswg.org/css-shadow/#slotted-pseudo)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.slotted"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <template id="person-template">
    	<div>
    		<h2>Карточка</h2>
    		<slot name="person-name">ИМЯ НЕ УКАЗАНО</slot>
    		<ul>
    			<li><slot name="person-age">ВОЗРАСТ НЕ УКАЗАН</slot></li>
    			<li><slot name="person-occupation">ЗАНЯТИЕ НЕ УКАЗАНО</slot></li>
    		</ul>
    	</div>
    </template>

    <person-details>
    	<p slot="person-name">Чудо-женщина</p>
    	<span slot="person-age">Бессмертна</span>
    	<span slot="person-occupation">Супергерой</span>
    </person-details>
    ```

=== "JavaScript"

    ```js
    customElements.define(
    	"person-details",
    	class extends HTMLElement {
    		constructor() {
    			super();
    			const template = document.getElementById("person-template");
    			const shadowRoot = this.attachShadow({ mode: "open" });
    			const style = document.createElement("style");
    			style.textContent =
    				"div { padding: 10px; border: 1px solid gray; width: 200px; margin: 10px; }" +
    				"h2 { margin: 0 0 10px; }" +
    				"ul { margin: 0; }" +
    				"p { margin: 10px 0; }" +
    				"::slotted(*) { color: gray; font-family: sans-serif; } " +
    				"::slotted(span) { text-decoration: underline; } ";

    			shadowRoot.appendChild(style);
    			shadowRoot.appendChild(document.importNode(template.content, true));
    		}
    	},
    );
    ```

Все элементы, помещённые в слоты, получают серый цвет и шрифт без засечек. Элементы `<span>` дополнительно подчёркиваются, чтобы отличаться от `<p>`.

## Ссылки

-   Псевдоэлемент [`::slotted()`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::slotted) <sup><small>MDN</small></sup>
-   [`:host`](host.md)
-   [`:host()`](host-function.md)
-   [`:host-context()`](host-context.md)
-   [`:has-slotted`](has-slotted.md)
-   [`<slot>`](../html/slot.md)
-   [`<template>`](../html/template.md)
