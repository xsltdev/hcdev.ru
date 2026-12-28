---
description: Псевдоэлемент ::highlight() применяет стили к пользовательской подсветке, зарегистрированной через HighlightRegistry.
---

# ::highlight()

Псевдоэлемент **`::highlight()`** применяет стили к пользовательской подсветке.

Пользовательская подсветка — это набор объектов `AbstractRange`, зарегистрированный на странице через `HighlightRegistry`.

`::highlight()` следует особой модели наследования, общей для всех псевдоэлементов подсветки.

## Синтаксис

```css
::highlight(custom-highlight-name) {
	/* ... */
}
```

### Значения

`custom-highlight-name`

: Имя пользовательской подсветки, зарегистрированной в `CSS.highlights`.

## Описание

С `::highlight()` можно использовать только некоторые свойства CSS:

-   `color`
-   `background-color`
-   `text-decoration` и связанные свойства
-   `text-shadow`
-   `-webkit-text-stroke-color`, `-webkit-text-fill-color` и `-webkit-text-stroke-width`

В частности, `background-image` игнорируется.

## Спецификации

-   [CSS Custom Highlight API Module Level 1](https://drafts.csswg.org/css-highlight-api/#custom-highlight-pseudo)
-   [CSS Pseudo-Elements Module Level 4](https://drafts.csswg.org/css-pseudo/#selectordef-highlight-highlight-name-selector)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.highlight"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p id="rainbow-text">CSS Custom Highlight API rainbow</p>
    ```

=== "CSS"

    ```css
    #rainbow-text {
    	font-family: monospace;
    	font-size: 1.5rem;
    }

    ::highlight(rainbow-color-1) {
    	color: violet;
    	text-decoration: underline;
    }

    ::highlight(rainbow-color-2) {
    	color: purple;
    	text-decoration: underline;
    }

    ::highlight(rainbow-color-3) {
    	color: blue;
    	text-decoration: underline;
    }

    ::highlight(rainbow-color-4) {
    	color: green;
    	text-decoration: underline;
    }

    ::highlight(rainbow-color-5) {
    	color: yellow;
    	text-decoration: underline;
    }

    ::highlight(rainbow-color-6) {
    	color: orange;
    	text-decoration: underline;
    }

    ::highlight(rainbow-color-7) {
    	color: red;
    	text-decoration: underline;
    }
    ```

=== "JavaScript"

    ```js
    const textNode = document.getElementById("rainbow-text").firstChild;

    if (!CSS.highlights) {
    	textNode.textContent =
    		"CSS Custom Highlight API не поддерживается в этом браузере!";
    }

    const highlights = [];
    for (let i = 0; i < 7; i++) {
    	const colorHighlight = new Highlight();
    	highlights.push(colorHighlight);
    	CSS.highlights.set(`rainbow-color-${i + 1}`, colorHighlight);
    }

    for (let i = 0; i < textNode.textContent.length; i++) {
    	const range = new Range();
    	range.setStart(textNode, i);
    	range.setEnd(textNode, i + 1);
    	highlights[i % 7].add(range);
    }
    ```

Каждый символ текста попадает в одну из семи подсветок и получает свой цвет и подчёркивание.

## Ссылки

-   Псевдоэлемент [`::highlight()`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::highlight) <sup><small>MDN</small></sup>
-   [`::selection`](selection.md)
