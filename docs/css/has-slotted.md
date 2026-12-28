---
description: Псевдокласс :has-slotted находит элемент slot, которому назначено содержимое, отличное от содержимого по умолчанию.
---

# :has-slotted

Псевдокласс **`:has-slotted`** находит элемент [`<slot>`](../html/slot.md), содержимое которого не пустое и не является значением по умолчанию.

!!!note "Примечание"

	Даже один текстовый узел из пробельных символов достаточен, чтобы `:has-slotted` применился.

Псевдокласс работает только в CSS внутри shadow DOM.

```css
/* Содержимое <slot> задано и не является значением по умолчанию */
:has-slotted {
	color: green;
}

/* Слот пуст или показывает содержимое по умолчанию */
:not(:has-slotted) {
	color: red;
}
```

## Синтаксис

```css
:has-slotted {
	/* ... */
}
```

## Спецификации

-   [CSS Shadow Module Level 1](https://drafts.csswg.org/css-shadow/#the-has-slotted-pseudo)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.has-slotted"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p>
    	<template shadowrootmode="open">
    		<style>
    			:has-slotted {
    				color: rebeccapurple;
    			}
    		</style>
    		<slot name="one">Заполнитель 1</slot>
    		<slot name="two">Заполнитель 2</slot>
    	</template>
    	<span slot="one">Содержимое слота</span>
    </p>
    ```

Слот, которому назначено содержимое, совпадает с `:has-slotted` и получает цвет `rebeccapurple`. Второй слот остаётся с содержимым по умолчанию.

## Ссылки

-   Псевдокласс [`:has-slotted`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:has-slotted) <sup><small>MDN</small></sup>
-   [`<template>`](../html/template.md)
-   [`<slot>`](../html/slot.md)
-   [`::slotted()`](slotted.md)
