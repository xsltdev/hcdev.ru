---
description: Псевдоэлемент ::target-text представляет текст, к которому выполнена прокрутка, если браузер поддерживает текстовые фрагменты.
---

# ::target-text

Псевдоэлемент **`::target-text`** представляет текст, к которому выполнена прокрутка, если браузер поддерживает текстовые фрагменты. Он позволяет выбрать, как подсветить этот фрагмент.

`::target-text` следует особой модели наследования, общей для всех псевдоэлементов подсветки.

## Синтаксис

```css
::target-text {
	/* ... */
}
```

## Спецификации

-   [CSS Pseudo-Elements Module Level 4](https://drafts.csswg.org/css-pseudo/#selectordef-target-text)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.target-text"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p id="quote">
    	Текстовые фрагменты позволяют прокрутить страницу к выделенному отрывку.
    </p>
    <p>
    	<a href="#:~:text=прокрутить%20страницу">Перейти к фрагменту</a>
    </p>
    ```

=== "CSS"

    ```css
    ::target-text {
    	background-color: rebeccapurple;
    	color: white;
    }
    ```

Если браузер поддерживает текстовые фрагменты, переход по ссылке подсветит найденный отрывок фиолетовым фоном и белым текстом.

## Ссылки

-   Псевдоэлемент [`::target-text`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::target-text) <sup><small>MDN</small></sup>
-   [`:target`](target.md)
