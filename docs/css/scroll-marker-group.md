---
description: Свойство scroll-marker-group управляет созданием псевдоэлемента ::scroll-marker-group у контейнера прокрутки и его положением относительно содержимого.
---

# scroll-marker-group

Свойство **`scroll-marker-group`** управляет тем, создаётся ли у контейнера прокрутки псевдоэлемент `::scroll-marker-group`. Если группа создаётся, свойство также задаёт, располагается ли она до или после содержимого контейнера в визуальном порядке и порядке обхода клавишей Tab. Свойство экспериментальное.

Чтобы сделать контейнером группы маркеров уже существующий элемент с набором элементов [`<a>`](../html/a.md), используйте [`scroll-target-group`](scroll-target-group.md).

## Синтаксис

```css
/* Одиночные значения */
scroll-marker-group: before;
scroll-marker-group: after;
scroll-marker-group: none;

/* Общие значения */
scroll-marker-group: inherit;
scroll-marker-group: initial;
scroll-marker-group: revert;
scroll-marker-group: revert-layer;
scroll-marker-group: unset;
```

### Значения

`before`

: Создаётся псевдоэлемент `::scroll-marker-group` как сосед дочерних DOM-элементов контейнера прокрутки, непосредственно перед ними и перед любыми созданными псевдоэлементами `::scroll-button()`. Группа маркеров стоит в начале порядка обхода Tab и порядка блоков раскладки контейнера.

`after`

: Создаётся псевдоэлемент `::scroll-marker-group` как сосед дочерних DOM-элементов контейнера прокрутки, непосредственно перед ними и перед любыми созданными псевдоэлементами `::scroll-button()`. Группа маркеров стоит в конце порядка обхода Tab и порядка блоков раскладки контейнера, но не меняет структуру DOM.

`none`

: Псевдоэлемент `::scroll-marker-group` не создаётся. Это значение по умолчанию.

!!!note "Примечание"

	Для доступности визуальное положение группы маркеров лучше совмещать с порядком Tab: при размещении группы в начале содержимого используйте `before`, при размещении в конце — `after`.

## Спецификации

-   [CSS Overflow Module Level 5](https://drafts.csswg.org/css-overflow-5/#scroll-marker-group-property)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.scroll-marker-group"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <ul>
    	<li>Пункт 1</li>
    	<li>Пункт 2</li>
    	<li>Пункт 3</li>
    	<li>Пункт 4</li>
    	<li>Пункт 5</li>
    	<li>Пункт 6</li>
    </ul>
    ```

=== "CSS"

    ```css
    ul {
    	display: flex;
    	gap: 4vw;
    	padding-left: 0;
    	overflow-x: auto;
    	scroll-snap-type: x mandatory;
    	scroll-marker-group: after;
    }

    li {
    	list-style-type: none;
    	background-color: #eeeeee;
    	flex: 0 0 33%;
    	scroll-snap-align: start;
    	text-align: center;
    	line-height: 5;
    }

    li::scroll-marker {
    	content: " ";
    	border: 1px solid red;
    	height: 1em;
    	width: 1em;
    }

    ::scroll-marker-group {
    	display: flex;
    	gap: 0.2em;
    }

    ::scroll-marker:target-current {
    	background: red;
    }
    ```

Группа маркеров появляется после содержимого карусели. Маркер текущего элемента выделяется псевдоклассом `:target-current`.

## Ссылки

-   Свойство [`scroll-marker-group`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/scroll-marker-group) <sup><small>MDN</small></sup>
-   [`scroll-target-group`](scroll-target-group.md)
-   [`scroll-snap-type`](scroll-snap-type.md)
-   [`scroll-snap-align`](scroll-snap-align.md)
