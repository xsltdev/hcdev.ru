---
description: Псевдоэлемент ::column представляет отдельные колонки, которые создаёт многоколоночная раскладка CSS. Псевдоэлемент экспериментальный.
---

# ::column

Псевдоэлемент **`::column`** представляет отдельные колонки, которые появляются, когда контейнер раскладывает содержимое в несколько колонок средствами многоколоночной раскладки CSS. Он позволяет применять к этим фрагментам стили, которые не влияют на раскладку. Псевдоэлемент экспериментальный.

## Синтаксис

```css
::column {
	/* ... */
}
```

## Описание

Когда содержимое контейнера раскладывается в несколько колонок, например свойством [`column-count`](column-count.md), для каждой колонки создаётся псевдоэлемент `::column`.

`::column` принимает только свойства привязки прокрутки, которые применяются к элементам внутри контейнера прокрутки, в том числе [`scroll-margin`](scroll-margin.md), [`scroll-snap-align`](scroll-snap-align.md) и [`scroll-snap-stop`](scroll-snap-stop.md).

У `::column` может быть псевдоэлемент [`::scroll-marker`](scroll-marker.md). Другие псевдоэлементы, такие как `::before` и `::after`, на `::column` не создаются. Запись `::column::scroll-marker` создаёт маркер для каждой колонки исходного контейнера прокрутки; эти маркеры наследуют стили от исходного элемента `::column`, а не от самой колонки.

Это полезно для CSS-каруселей: `::column` может создать маркеры прокрутки для каждой колонки и сделать их целями привязки.

Набор свойств, которые можно применять к `::column`, сейчас очень ограничен и в будущем может расшириться. Будущие свойства тоже будут ограничены теми, что не влияют на раскладку.

## Спецификации

-   [CSS Multi-column Layout Module Level 2](https://drafts.csswg.org/css-multicol-2/#column-pseudo)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.column"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <ul>
    	<li><h2>Элемент 1</h2></li>
    	<li><h2>Элемент 2</h2></li>
    	<li><h2>Элемент 3</h2></li>
    	<li><h2>Элемент 4</h2></li>
    	<li><h2>Элемент 5</h2></li>
    	<li><h2>Элемент 6</h2></li>
    </ul>
    ```

=== "CSS"

    ```css
    ul {
    	width: 100vw;
    	height: 300px;
    	padding: 10px;
    	overflow-x: scroll;
    	scroll-snap-type: x mandatory;
    	columns: 1;
    	text-align: center;
    	scroll-marker-group: after;
    }

    li {
    	list-style-type: none;
    	display: inline-block;
    	height: 100%;
    	width: 200px;
    	text-align: left;
    	background-color: #eeeeee;
    	outline: 1px solid #dddddd;
    	padding: 0 20px;
    	margin: 0 10px;
    }

    li:nth-child(even) {
    	background-color: cyan;
    }

    ul::column {
    	scroll-snap-align: center;
    }

    ::scroll-marker-group {
    	display: flex;
    	gap: 0.4em;
    	place-content: center;
    }

    ul::column::scroll-marker {
    	content: "";
    	width: 16px;
    	height: 16px;
    	background-color: transparent;
    	border: 2px solid black;
    	border-radius: 10px;
    }

    ul::column::scroll-marker:target-current {
    	background-color: black;
    }
    ```

Список прокручивается по горизонтали и привязывается к колонкам. Для каждой колонки создаётся маркер, а текущий маркер выделяется через [`:target-current`](target-current.md).

## Ссылки

-   Псевдоэлемент [`::column`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::column) <sup><small>MDN</small></sup>
-   [`columns`](columns.md)
-   [`::scroll-marker`](scroll-marker.md)
-   [`::scroll-marker-group`](scroll-marker-group-pseudo-element.md)
-   [`:target-current`](target-current.md)
