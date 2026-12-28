---
description: Псевдоэлемент ::grammar-error представляет фрагмент текста, который браузер пометил как грамматически неверный.
---

# ::grammar-error

Псевдоэлемент **`::grammar-error`** представляет фрагмент текста, который браузер пометил как грамматически неверный.

`::grammar-error` следует особой модели наследования, общей для всех псевдоэлементов подсветки.

## Синтаксис

```css
::grammar-error {
	/* ... */
}
```

## Описание

В правиле с `::grammar-error` можно использовать только небольшой набор свойств CSS:

-   `color`
-   `background-color`
-   `cursor`
-   `caret-color`
-   `outline` и его составляющие
-   `text-decoration` и связанные свойства
-   `text-emphasis-color`
-   `text-shadow`

## Спецификации

-   [CSS Pseudo-Elements Module Level 4](https://drafts.csswg.org/css-pseudo/#selectordef-grammar-error)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.grammar-error"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p contenteditable spellcheck="true">
    	My friends is coming to the party tonight.
    </p>
    ```

=== "CSS"

    ```css
    ::grammar-error {
    	text-decoration: underline red;
    	color: red;
    }
    ```

Браузеры, которые поддерживают проверку грамматики, выделят помеченные ошибки указанными стилями.

## Ссылки

-   Псевдоэлемент [`::grammar-error`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::grammar-error) <sup><small>MDN</small></sup>
-   [`::spelling-error`](spelling-error.md)
-   [`text-decoration-line`](text-decoration-line.md)
