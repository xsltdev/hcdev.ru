---
description: Псевдоэлемент ::scroll-marker представляет маркер прокрутки элемента и помещается в группу маркеров ближайшего контейнера прокрутки. Псевдоэлемент экспериментальный.
---

# ::scroll-marker

Псевдоэлемент **`::scroll-marker`** может быть создан внутри любого элемента и представляет его маркер прокрутки. Маркер помещается в [`::scroll-marker-group`](scroll-marker-group-pseudo-element.md) ближайшего предка-контейнера прокрутки. Маркер ведёт себя как ссылка [`<a>`](../html/a.md), цель прокрутки которой — исходный элемент маркера: при активации контейнер прокручивается к этому элементу. Псевдоэлемент экспериментальный.

## Синтаксис

```css
::scroll-marker {
	/* ... */
}
```

## Описание

`::scroll-marker` создаётся у элемента, когда свойство `content` этого псевдоэлемента задано значением, отличным от `none`, и у элемента есть предок-контейнер прокрутки со значением [`scroll-marker-group`](scroll-marker-group.md), отличным от `none`.

Псевдоэлемент `::scroll-marker-group` контейнера автоматически содержит все маркеры, созданные у контейнера или его потомков. Их можно располагать и оформлять как группу; обычно так делают индикатор позиции в CSS-карусели. Отдельные маркеры позволяют перейти к связанным фрагментам содержимого.

!!!note "Примечание"

	Контейнер группы маркеров можно создать и из уже существующего контейнера с помощью [`scroll-target-group`](scroll-target-group.md): ссылки `<a>` с фрагментными идентификаторами тогда ведут себя как маркеры прокрутки.

Когда группа маркеров создаётся у контейнера прокрутки свойством `scroll-marker-group`, контейнер получает семантику `tablist`/`tab`. К нему можно перейти клавишей `Tab`, затем перемещаться между «страницами» стрелками; состояние маркеров и кнопок прокрутки при этом обновляется. Между маркерами также можно переходить клавишей `Tab`.

## Спецификации

-   [CSS Overflow Module Level 5](https://drafts.csswg.org/css-overflow-5/#scroll-marker-pseudo)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.scroll-marker"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <ul>
    	<li>Элемент 1</li>
    	<li>Элемент 2</li>
    	<li>Элемент 3</li>
    	<li>Элемент 4</li>
    	<li>Элемент 5</li>
    	<li>Элемент 6</li>
    	<li>Элемент 7</li>
    	<li>Элемент 8</li>
    </ul>
    ```

=== "CSS"

    ```css
    ul {
    	display: flex;
    	gap: 4vw;
    	padding-left: 0;
    	overflow-x: auto;
    	overscroll-behavior-x: contain;
    	scroll-snap-type: x mandatory;
    	scroll-marker-group: after;
    }

    li {
    	list-style-type: none;
    	background-color: #eeeeee;
    	flex: 0 0 33%;
    	height: 100px;
    	padding-top: 20px;
    	scroll-snap-align: start;
    	text-align: center;
    	counter-increment: markers;
    }

    li::scroll-marker {
    	content: counter(markers);
    	font-family: sans-serif;
    	width: fit-content;
    	height: 1em;
    	padding: 5px;
    	color: black;
    	text-decoration: none;
    	border: 2px solid rgb(0 0 0 / 0.15);
    	border-radius: 0.5em;
    	background-color: #eeeeee;
    }

    li:first-child::scroll-marker {
    	content: "Первый";
    }

    li:last-child::scroll-marker {
    	content: "Последний";
    }

    ::scroll-marker-group {
    	display: flex;
    	gap: 0.4em;
    	place-content: center;
    }

    ::scroll-marker:hover {
    	background-color: #ddcccc;
    }

    ::scroll-marker:target-current {
    	background-color: purple;
    	color: white;
    }
    ```

Для каждого пункта списка создаётся маркер с номером из счётчика `markers`. Первый и последний маркеры получают текстовые подписи, а текущий выделяется через [`:target-current`](target-current.md).

## Ссылки

-   Псевдоэлемент [`::scroll-marker`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::scroll-marker) <sup><small>MDN</small></sup>
-   [`scroll-marker-group`](scroll-marker-group.md)
-   [`scroll-target-group`](scroll-target-group.md)
-   [`::scroll-button()`](scroll-button.md)
-   [`::scroll-marker-group`](scroll-marker-group-pseudo-element.md)
-   [`:target-current`](target-current.md)
-   [`:target-before`](target-before.md)
-   [`:target-after`](target-after.md)
