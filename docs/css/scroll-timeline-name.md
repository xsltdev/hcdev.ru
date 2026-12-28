---
description: Свойство scroll-timeline-name задаёт имя именованной шкалы прогресса прокрутки.
---

# scroll-timeline-name

Свойство **`scroll-timeline-name`** задаёт имя именованной шкалы прогресса прокрутки.

## Синтаксис

```css
/* Ключевое слово */
scroll-timeline-name: none;

/* Именованная шкала */
scroll-timeline-name: --custom_name_for_timeline;

/* Общие значения */
scroll-timeline-name: inherit;
scroll-timeline-name: initial;
scroll-timeline-name: revert;
scroll-timeline-name: revert-layer;
scroll-timeline-name: unset;
```

### Значения

`none`

: У шкалы нет имени.

`<dashed-ident>`

: Произвольный пользовательский идентификатор имени шкалы прогресса прокрутки, на который затем можно сослаться в свойстве `animation-timeline`.

## Описание

Шкала прогресса прокрутки меняется, когда прокручиваемый элемент (_scroller_) прокручивается сверху вниз или слева направо.

Свойство задают на контейнере, который предоставляет шкалу. Имя затем указывают в объявлении `animation-timeline`, чтобы прогресс анимации следовал за прокруткой этого контейнера.

Если элемент не переполняется по оси шкалы или переполнение скрыто либо обрезано, шкала не создаётся.

Свойства `scroll-timeline-name` и [`scroll-timeline-axis`](scroll-timeline-axis.md) можно задать сокращением [`scroll-timeline`](scroll-timeline.md).

## Спецификации

-   [Scroll-driven Animations](https://drafts.csswg.org/scroll-animations/#scroll-timeline-name)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.scroll-timeline-name"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div id="container">
    	<div id="square"></div>
    	<div id="stretcher"></div>
    </div>
    ```

=== "CSS"

    ```css
    #container {
    	height: 300px;
    	overflow-y: scroll;
    	scroll-timeline-name: --square-timeline;
    	position: relative;
    }

    #square {
    	background-color: deeppink;
    	width: 100px;
    	height: 100px;
    	margin-top: 100px;
    	animation-name: rotateAnimation;
    	animation-duration: 1ms;
    	animation-timeline: --square-timeline;
    	position: absolute;
    	bottom: 0;
    }

    #stretcher {
    	height: 600px;
    	background: #dedede;
    }

    @keyframes rotateAnimation {
    	from {
    		transform: rotate(0deg);
    	}

    	to {
    		transform: rotate(360deg);
    	}
    }
    ```

Ось не указана, поэтому используется вертикальная ось по умолчанию. Элемент `#stretcher` создаёт переполнение, без которого шкала прокрутки не появилась бы.

## Ссылки

-   Свойство [`scroll-timeline-name`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/scroll-timeline-name) <sup><small>MDN</small></sup>
-   [`scroll-timeline`](scroll-timeline.md)
-   [`scroll-timeline-axis`](scroll-timeline-axis.md)
-   [`timeline-scope`](timeline-scope.md)
