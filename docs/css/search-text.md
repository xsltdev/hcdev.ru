---
description: Псевдоэлемент ::search-text применяет стили к результатам поиска «Найти на странице». Псевдоэлемент экспериментальный.
---

# ::search-text

Псевдоэлемент **`::search-text`** применяет стили к результатам поиска, которые находит функция браузера «Найти» или «Найти на странице». Псевдоэлемент экспериментальный.

## Синтаксис

```css
::search-text {
	/* ... */
}
```

## Описание

Большинство браузеров умеют искать текст на странице. `::search-text` — один из псевдоэлементов подсветки — позволяет применить ограниченный набор стилей к найденным фрагментам.

Не все браузеры и версии подсвечивают результаты поиска так, чтобы их можно было оформить через CSS. В таких случаях `::search-text` может быть не реализован или просто игнорироваться.

Сам по себе селектор `::search-text` оформляет результаты поиска в любом месте страницы. Чтобы ограничить оформление, его сочетают с другими селекторами, например `section::search-text`.

`::search-text` можно сочетать с псевдоклассом [`:current`](current.md), чтобы отдельно оформить текущий результат:

```css
p::search-text {
	color: white;
	background-color: purple;
}

p::search-text:current {
	background-color: crimson;
}
```

### Допустимые свойства

С `::search-text` можно использовать ограниченный набор свойств:

-   `color`
-   `background-color`
-   сокращение `text-decoration` и связанные свойства:
    -   `text-decoration-line`: только значения `grammar-error`, `spelling-error`, `line-through`, `none` и `underline`;
    -   `text-decoration-color`
    -   `text-decoration-style`
    -   `text-decoration-thickness`
    -   `text-decoration-skip-ink`
-   `text-underline-offset`
-   `text-shadow`

### Наследование

`::search-text` следует особой модели наследования, общей для всех псевдоэлементов подсветки: стили наследуются и от родительских элементов, и от псевдоэлементов родителей.

### Доступность

Меняйте оформление результатов поиска умеренно, особенно из эстетических соображений. Неожиданная смена этих стилей может помешать понять работу поиска.

Основной сценарий `::search-text` — повысить контраст по сравнению со стилями браузера. При настройке подсветки важно сохранить достаточный контраст между цветом текста и фона.

## Спецификации

-   [CSS Pseudo-Elements Module Level 4](https://drafts.csswg.org/css-pseudo-4/#selectordef-search-text)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.search-text"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p>
    	Lorem ipsum dolor sit amet, consectetur adipiscing elit. Donec finibus est
    	eget eros congue pellentesque. Etiam a augue accumsan, scelerisque nisl sit
    	amet, lobortis nulla. Aliquam condimentum eu orci eu elementum.
    </p>
    ```

=== "CSS"

    ```css
    p {
    	font-size: 1.5rem;
    	line-height: 1.5;
    	width: 90%;
    	margin: 0 auto;
    }

    ::search-text {
    	background-color: purple;
    	color: white;
    	text-shadow: 1px 1px 1px black;
    }

    ::search-text:current {
    	background-color: crimson;
    	text-decoration-line: underline;
    	text-decoration-color: yellow;
    	text-decoration-thickness: 3px;
    }
    ```

Откройте поиск по странице и найдите слово, которое встречается несколько раз, например `amet`. Текущий результат отличается от остальных.

## Ссылки

-   Псевдоэлемент [`::search-text`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::search-text) <sup><small>MDN</small></sup>
-   [`:current`](current.md)
-   [`::selection`](selection.md)
