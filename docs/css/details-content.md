---
description: Псевдоэлемент ::details-content представляет раскрываемое и сворачиваемое содержимое элемента details.
---

# ::details-content

Псевдоэлемент **`::details-content`** представляет раскрываемое и сворачиваемое содержимое элемента [`<details>`](../html/details.md).

## Синтаксис

```css
selector::details-content {
	/* ... */
}
```

## Спецификации

-   [CSS Pseudo-Elements Module Level 4](https://drafts.csswg.org/css-pseudo-4/#details-content-pseudo)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.details-content"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <details>
    	<summary>Нажмите меня</summary>
    	<p>Здесь находится содержимое</p>
    </details>
    ```

=== "CSS"

    ```css
    details::details-content {
    	background-color: #a29bfe;
    	opacity: 0;
    	transition:
    		opacity 600ms,
    		content-visibility 600ms allow-discrete;
    }

    details[open]::details-content {
    	opacity: 1;
    }
    ```

Содержимое получает фиолетовый фон. При раскрытии оно плавно проявляется, при сворачивании — исчезает. Переход `content-visibility` с `allow-discrete` нужен, чтобы содержимое оставалось видимым на всём протяжении анимации прозрачности.

## Ссылки

-   Псевдоэлемент [`::details-content`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::details-content) <sup><small>MDN</small></sup>
-   [`<details>`](../html/details.md)
-   [`<summary>`](../html/summary.md)
