---
description: Псевдоэлемент ::spelling-error представляет фрагмент текста, который браузер пометил как написанный с ошибкой.
---

# ::spelling-error

Псевдоэлемент **`::spelling-error`** представляет фрагмент текста, который браузер пометил как написанный с ошибкой.

`::spelling-error` следует особой модели наследования, общей для всех псевдоэлементов подсветки.

## Синтаксис

```css
::spelling-error {
	/* ... */
}
```

## Описание

В правиле с `::spelling-error` можно использовать только небольшой набор свойств CSS:

-   `color`
-   `background-color`
-   `cursor`
-   `caret-color`
-   `outline` и его составляющие
-   `text-decoration` и связанные свойства
-   `text-emphasis-color`
-   `text-shadow`

## Спецификации

-   [CSS Pseudo-Elements Module Level 4](https://drafts.csswg.org/css-pseudo/#selectordef-spelling-error)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.spelling-error"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p contenteditable spellcheck="true">
    	My friends are coegdfgfddffbgning to the party tonight.
    </p>
    ```

=== "CSS"

    ```css
    ::spelling-error {
    	text-decoration: wavy red underline;
    }
    ```

Браузеры, которые поддерживают проверку орфографии, выделят помеченные ошибки волнистым красным подчёркиванием.

## Ссылки

-   Псевдоэлемент [`::spelling-error`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::spelling-error) <sup><small>MDN</small></sup>
-   [`::grammar-error`](grammar-error.md)
