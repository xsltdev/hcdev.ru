---
description: Псевдоэлемент ::scroll-button() представляет кнопку управления прокруткой контейнера. Псевдоэлемент экспериментальный.
---

# ::scroll-button()

Псевдоэлемент **`::scroll-button()`** представляет кнопку управления прокруткой контейнера. Кнопки создаются у контейнеров прокрутки, когда значение `content` не равно `none`. Направление прокрутки задаёт параметр. Псевдоэлемент экспериментальный.

## Синтаксис

```css
::scroll-button(<scroll-button-direction>) {
	/* ... */
}
```

### Значения

`<scroll-button-direction>`

: Направление кнопки прокрутки. Доступны значения:

-   `*` — все кнопки прокрутки исходного элемента;
-   `down` — кнопка прокрутки вниз;
-   `left` — кнопка прокрутки влево;
-   `right` — кнопка прокрутки вправо;
-   `up` — кнопка прокрутки вверх;
-   `block-end` — кнопка прокрутки в направлении block-end;
-   `block-start` — кнопка прокрутки в направлении block-start;
-   `inline-end` — кнопка прокрутки в направлении inline-end;
-   `inline-start` — кнопка прокрутки в направлении inline-start.

Спецификация также определяет значения `next` и `prev`, но сейчас их не поддерживает ни один браузер.

## Описание

Псевдоэлементы `::scroll-button()` создаются внутри контейнера прокрутки, только когда их свойство `content` задано значением, отличным от `none`. Они появляются как соседи дочерних элементов контейнера, непосредственно перед ними и перед любым [`::scroll-marker-group`](scroll-marker-group-pseudo-element.md), созданным у контейнера.

У одного контейнера можно создать до четырёх кнопок: они прокручивают содержимое к началу и концу блочной и строчной осей. Аргумент селектора задаёт направление. Значение `*` позволяет оформить все кнопки одним правилом.

Созданные кнопки ведут себя как обычные элементы [`<button>`](../html/button.md), включая стили браузера по умолчанию. Они получают фокус, доступны вспомогательным технологиям и активируются как обычные кнопки. При нажатии содержимое контейнера прокручивается в указанном направлении на одну «страницу», примерно на размер контейнера, как при нажатии клавиш `PgUp` и `PgDn`.

Рекомендуется включить привязку прокрутки и сделать целью привязки каждый фрагмент, к которому нужно прокручивать. Тогда кнопка прокрутит содержимое к цели на одну «страницу» дальше. Без привязки кнопки тоже работают, но результат может отличаться от ожидаемого.

Если дальше в направлении кнопки прокрутить нельзя, кнопка автоматически отключается, иначе остаётся включённой. Состояния можно оформить псевдоклассами [`:enabled`](enabled.md) и [`:disabled`](disabled.md).

## Спецификации

-   [CSS Overflow Module Level 5](https://drafts.csswg.org/css-overflow-5/#scroll-buttons)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.scroll-button"></bndby-browser-compat>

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
    	anchor-name: --my-carousel;
    }

    li {
    	list-style-type: none;
    	background-color: #eeeeee;
    	flex: 0 0 100%;
    	height: 100px;
    	padding-top: 20px;
    	scroll-snap-align: start;
    	text-align: center;
    }

    ul::scroll-button(*) {
    	border: 0;
    	font-size: 2rem;
    	background: none;
    	color: black;
    	opacity: 0.7;
    	cursor: pointer;
    	position: absolute;
    	position-anchor: --my-carousel;
    	align-self: anchor-center;
    }

    ul::scroll-button(*):hover,
    ul::scroll-button(*):focus {
    	opacity: 1;
    }

    ul::scroll-button(*):active {
    	translate: 1px 1px;
    }

    ul::scroll-button(*):disabled {
    	opacity: 0.2;
    	cursor: unset;
    }

    ul::scroll-button(left) {
    	content: "◄";
    	right: calc(anchor(left) - 45px);
    }

    ul::scroll-button(right) {
    	content: "►";
    	left: calc(anchor(right) - 45px);
    }
    ```

Кнопки создаются заданием `content` и располагаются по бокам карусели с помощью якорного позиционирования и функций [`anchor()`](anchor.md) и [`calc()`](calc.md). Отдельный альтернативный текст для значков не нужен: браузер сам задаёт доступные имена.

## Ссылки

-   Псевдоэлемент [`::scroll-button()`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::scroll-button) <sup><small>MDN</small></sup>
-   [`scroll-marker-group`](scroll-marker-group.md)
-   [`::scroll-marker-group`](scroll-marker-group-pseudo-element.md)
-   [`::scroll-marker`](scroll-marker.md)
-   [`::column`](column.md)
-   [`:target-current`](target-current.md)
