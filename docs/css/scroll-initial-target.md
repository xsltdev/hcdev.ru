---
description: Свойство scroll-initial-target задаёт элементы, к которым контейнер прокрутки может привязаться при первом отображении.
---

# scroll-initial-target

Свойство **`scroll-initial-target`** задаёт элементы, которые могут стать целями привязки, когда их контейнер прокрутки впервые появляется на странице. Свойство экспериментальное.

## Синтаксис

```css
/* Ключевые слова */
scroll-initial-target: none;
scroll-initial-target: nearest;

/* Общие значения */
scroll-initial-target: inherit;
scroll-initial-target: initial;
scroll-initial-target: revert;
scroll-initial-target: revert-layer;
scroll-initial-target: unset;
```

### Значения

`none`

: Элемент не является начальной целью прокрутки. Это значение по умолчанию.

`nearest`

: Элемент может стать начальной целью прокрутки для ближайшего предка-контейнера прокрутки.

## Описание

Если у нескольких элементов или псевдоэлементов внутри контейнера задано `nearest`, начальной целью привязки становится первый элемент в порядке дерева.

Если начальное положение прокрутки контейнера одновременно задают свойство распределения содержимого `place-content` и `scroll-initial-target` у потомков, побеждает первый потомок с `scroll-initial-target: nearest`.

## Спецификации

-   [CSS Scroll Snap Module Level 2](https://drafts.csswg.org/css-scroll-snap-2/#propdef-scroll-initial-target)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.scroll-initial-target"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p><code>none</code> только у элемента 4</p>
    <div class="none">
    	<div>1</div>
    	<div>2</div>
    	<div>3</div>
    	<div class="set">4</div>
    	<div>5</div>
    </div>

    <p><code>nearest</code> только у элемента 4</p>
    <div class="nearest">
    	<div>1</div>
    	<div>2</div>
    	<div>3</div>
    	<div class="set">4</div>
    	<div>5</div>
    </div>

    <p><code>nearest</code> у чётных элементов</p>
    <div class="nearest">
    	<div>1</div>
    	<div class="set">2</div>
    	<div>3</div>
    	<div class="set">4</div>
    	<div>5</div>
    </div>
    ```

=== "CSS"

    ```css
    div.nearest,
    div.none {
    	display: flex;
    	overflow: auto;
    	scroll-snap-type: x mandatory;
    	font-size: 3rem;
    }

    div > div {
    	width: 90%;
    	min-width: 15rem;
    	flex: none;
    	scroll-snap-align: center;
    	scroll-snap-stop: always;
    	outline: 1px solid #333333;
    }

    .none .set {
    	scroll-initial-target: none;
    }

    .nearest .set {
    	scroll-initial-target: nearest;
    }
    ```

При первом отображении каждая строка привязывается к первому элементу с `nearest`, если такой есть.

## Ссылки

-   Свойство [`scroll-initial-target`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/scroll-initial-target) <sup><small>MDN</small></sup>
-   [`scroll-snap-type`](scroll-snap-type.md)
-   [`scroll-snap-align`](scroll-snap-align.md)
-   [`scroll-snap-stop`](scroll-snap-stop.md)
