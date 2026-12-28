---
description: Функциональный псевдокласс :state() находит пользовательские элементы, у которых задано указанное пользовательское состояние.
---

# :state()

Функциональный псевдокласс **`:state()`** находит пользовательские элементы, у которых задано указанное пользовательское состояние.

## Синтаксис

```css
:state(<custom-ident>) {
	/* ... */
}
```

### Значения

`<custom-ident>`

: Пользовательский идентификатор состояния, которое нужно найти у элемента.

## Описание

Элементы могут переходить между состояниями из-за действий пользователя и других причин. Встроенные элементы браузера оформляют через псевдоклассы вроде [`:hover`](hover.md) и [`:visited`](visited.md). Автономные пользовательские элементы, которые не наследуют встроенные элементы, могут открывать свои состояния, чтобы страница оформляла их через `:state()`.

Состояния пользовательского элемента представлены строковыми значениями. Их добавляют в объект `CustomStateSet`, связанный с элементом, или удаляют из него. Псевдокласс `:state()` совпадает с элементом, когда переданный идентификатор есть в `CustomStateSet` этого элемента.

`:state()` можно использовать и внутри реализации пользовательского элемента: для этого его помещают внутрь [`:host()`](host-function.md), и тогда состояние ищется только в shadow DOM текущего элемента.

Псевдоэлемент [`::part()`](part.md) вместе с `:state()` позволяет находить части теневого дерева, которые находятся в определённом состоянии. Части теневого дерева — это фрагменты shadow-дерева пользовательского элемента, явно открытые для оформления со страницы.

## Спецификации

-   [HTML Living Standard](https://html.spec.whatwg.org/multipage/semantics-other.html#selector-custom)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.state"></bndby-browser-compat>

## Пример

=== "CSS"

    ```css
    labeled-checkbox {
    	border: dashed red;
    }

    labeled-checkbox:state(checked) {
    	border: solid;
    }

    :host(:state(checked))::before {
    	content: "[x]";
    }

    question-box::part(checkbox) {
    	color: red;
    }

    question-box::part(checkbox):state(checked) {
    	color: green;
    	outline: dashed 1px green;
    }
    ```

=== "JavaScript"

    ```js
    shadowRoot.innerHTML = `<labeled-checkbox part="checkbox">Да</labeled-checkbox>`;
    ```

Первое правило меняет рамку автономного пользовательского элемента `<labeled-checkbox>`, когда он находится в состоянии `checked`. Правило `:host(:state(checked))` добавляет серую пометку `[x]` внутри реализации элемента. Правила с `::part(checkbox)` оформляют часть теневого дерева элемента `<question-box>` и отдельно — ту же часть в состоянии `checked`.

## Ссылки

-   Псевдокласс [`:state()`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:state) <sup><small>MDN</small></sup>
-   [`:host()`](host-function.md)
-   [`::part()`](part.md)
