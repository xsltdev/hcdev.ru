---
description: Сокращённое свойство scroll-timeline задаёт именованную шкалу прогресса прокрутки контейнера.
---

# scroll-timeline

Сокращённое свойство **`scroll-timeline`** задаёт именованную шкалу прогресса прокрутки. Прогресс шкалы меняется, когда прокручиваемый элемент (_scroller_) прокручивается сверху вниз или слева направо.

Свойство является сокращением для [`scroll-timeline-name`](scroll-timeline-name.md) и [`scroll-timeline-axis`](scroll-timeline-axis.md).

## Синтаксис

```css
/* Одно значение */
scroll-timeline: none;
scroll-timeline: --custom_name_for_timeline;

/* Два значения */
scroll-timeline: --custom_name_for_timeline block;
scroll-timeline: --custom_name_for_timeline x;
scroll-timeline: none inline;
scroll-timeline: none y;

/* Общие значения */
scroll-timeline: inherit;
scroll-timeline: initial;
scroll-timeline: revert;
scroll-timeline: revert-layer;
scroll-timeline: unset;
```

### Значения

`<scroll-timeline-name>`

: Значение `dashed-ident` или ключевое слово `none`.

`<scroll-timeline-axis>`

: Ключевое слово оси. По умолчанию `block`.

## Описание

Свойство задают на контейнере, который будет источником шкалы. Если у контейнера нет переполнения для прокрутки или переполнение скрыто либо обрезано, шкала не создаётся.

Имя шкалы, если оно не `none`, должно быть `dashed-ident` и начинаться с `--`. Это имя затем указывают в свойстве `animation-timeline` элемента, чтобы прогресс анимации следовал за прокруткой.

Если заданы и имя, и ось, порядок должен быть таким: сначала `<scroll-timeline-name>`, затем ось. Если ось указана первой, объявление недействительно и игнорируется.

## Спецификации

-   [Scroll-driven Animations](https://drafts.csswg.org/scroll-animations/#scroll-timeline-shorthand)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.scroll-timeline"></bndby-browser-compat>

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
    	scroll-timeline: --square-timeline y;
    	position: relative;
    }

    #square {
    	background-color: deeppink;
    	width: 100px;
    	height: 100px;
    	position: absolute;
    	bottom: 0;
    	animation: rotateAnimation 1ms linear;
    	animation-timeline: --square-timeline;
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

Квадрат поворачивается по мере вертикальной прокрутки контейнера. Длительность анимации зависит от скорости прокрутки, а не от значения `animation-duration`.

## Ссылки

-   Свойство [`scroll-timeline`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/scroll-timeline) <sup><small>MDN</small></sup>
-   [`scroll-timeline-name`](scroll-timeline-name.md)
-   [`scroll-timeline-axis`](scroll-timeline-axis.md)
-   [`timeline-scope`](timeline-scope.md)
