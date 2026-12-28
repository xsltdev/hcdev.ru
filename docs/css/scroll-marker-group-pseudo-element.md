---
description: Псевдоэлемент ::scroll-marker-group создаётся внутри контейнера прокрутки и содержит маркеры ::scroll-marker потомков этого контейнера. Псевдоэлемент экспериментальный.
---

# ::scroll-marker-group

Псевдоэлемент **`::scroll-marker-group`** создаётся внутри контейнера прокрутки и содержит псевдоэлементы [`::scroll-marker`](scroll-marker.md), созданные у потомков этого контейнера. Псевдоэлемент экспериментальный.

Создание этой группы и её положение относительно содержимого задаёт свойство [`scroll-marker-group`](scroll-marker-group.md).

## Синтаксис

```css
::scroll-marker-group {
	/* ... */
}
```

## Описание

Псевдоэлемент `::scroll-marker-group` контейнера прокрутки представляет контейнер группы маркеров. Он автоматически содержит маркеры, созданные у самого контейнера или его потомков, чтобы их можно было располагать и оформлять вместе. Обычно так делают индикатор позиции в CSS-карусели.

Чтобы псевдоэлемент появился, у контейнера прокрутки свойство `scroll-marker-group` должно быть задано значением, отличным от `none`. Значение определяет место группы в порядке обхода клавишей Tab и в порядке блоков раскладки, но не в структуре DOM: `before` ставит группу в начало, `after` — в конец.

!!!note "Примечание"

	Контейнер группы маркеров можно создать и из существующего элемента со ссылками [`<a>`](../html/a.md) с помощью [`scroll-target-group`](scroll-target-group.md).

Для доступности визуальное положение группы лучше совмещать с порядком обхода: если группа стоит в начале содержимого, используйте `before`; если в конце — `after`.

Когда группа создаётся у контейнера прокрутки свойством `scroll-marker-group`, контейнер получает семантику `tablist`/`tab`. К нему можно перейти клавишей `Tab`, затем перемещаться между «страницами» стрелками.

## Спецификации

-   [CSS Overflow Module Level 5](https://drafts.csswg.org/css-overflow-5/#scroll-marker-group-pseudo)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.scroll-marker-group"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <ul>
    	<li>
    		<h2>Страница 1</h2>
    	</li>
    	<li>
    		<h2>Страница 2</h2>
    	</li>
    	<li>
    		<h2>Страница 3</h2>
    	</li>
    	<li>
    		<h2>Страница 4</h2>
    	</li>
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
    	anchor-name: --my-carousel;
    }

    li {
    	list-style-type: none;
    	background-color: #eeeeee;
    	flex: 0 0 100%;
    	height: 200px;
    	padding-top: 20px;
    	scroll-snap-align: start;
    	text-align: center;
    }

    ul::scroll-marker-group {
    	display: flex;
    	justify-content: center;
    	gap: 20px;
    	position: absolute;
    	position-anchor: --my-carousel;
    	top: calc(anchor(bottom) - 70px);
    	justify-self: anchor-center;
    }

    li::scroll-marker {
    	width: 16px;
    	height: 16px;
    	background-color: transparent;
    	border: 2px solid black;
    	border-radius: 50%;
    	content: "";
    }

    li::scroll-marker:target-current {
    	background-color: black;
    }
    ```

Группа маркеров ставится после содержимого списка, выравнивается по центру и позиционируется относительно карусели функциями [`anchor()`](anchor.md) и [`calc()`](calc.md). Текущий маркер заливается чёрным.

## Ссылки

-   Псевдоэлемент [`::scroll-marker-group`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::scroll-marker-group) <sup><small>MDN</small></sup>
-   [`scroll-marker-group`](scroll-marker-group.md)
-   [`scroll-target-group`](scroll-target-group.md)
-   [`::scroll-marker`](scroll-marker.md)
-   [`::column`](column.md)
-   [`:target-current`](target-current.md)
-   [`:target-before`](target-before.md)
-   [`:target-after`](target-after.md)
