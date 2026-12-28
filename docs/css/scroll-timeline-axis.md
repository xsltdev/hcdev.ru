---
description: Свойство scroll-timeline-axis задаёт ось полосы прокрутки, которая управляет шкалой анимации, зависящей от прокрутки.
---

# scroll-timeline-axis

Свойство **`scroll-timeline-axis`** задаёт направление полосы прокрутки, которое будет управлять шкалой анимации, зависящей от прокрутки прокручиваемого элемента (_scroller_).

## Синтаксис

```css
/* Логические значения */
scroll-timeline-axis: block;
scroll-timeline-axis: inline;

/* Физические значения */
scroll-timeline-axis: y;
scroll-timeline-axis: x;

/* Общие значения */
scroll-timeline-axis: inherit;
scroll-timeline-axis: initial;
scroll-timeline-axis: revert;
scroll-timeline-axis: revert-layer;
scroll-timeline-axis: unset;
```

### Значения

`<axis>`

: Ключевое слово оси, описывающее направление области прокрутки, которая управляет анимацией. По умолчанию `block`.

## Описание

Свойство задают на контейнере, который предоставляет шкалу. Если контейнер не переполняется по выбранной оси или переполнение скрыто либо обрезано, шкала прогресса прокрутки не создаётся.

Свойства `scroll-timeline-axis` и [`scroll-timeline-name`](scroll-timeline-name.md) можно задать сокращением [`scroll-timeline`](scroll-timeline.md).

## Спецификации

-   [Scroll-driven Animations](https://drafts.csswg.org/scroll-animations/#propdef-scroll-timeline-axis)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.scroll-timeline-axis"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="content"></div>
    <div class="box animation"></div>
    ```

=== "CSS"

    ```css
    :root {
    	scroll-timeline-name: --my-scroller;
    	scroll-timeline-axis: x;
    }

    body {
    	margin: 0;
    	overflow-y: hidden;
    }

    .content {
    	height: 100vh;
    	width: 2000px;
    }

    .box {
    	width: 100px;
    	height: 100px;
    	border-radius: 10px;
    	background-color: rebeccapurple;
    	position: fixed;
    	top: 25px;
    	left: 25px;
    }

    .animation {
    	animation: rotate-appear 1ms linear;
    	animation-timeline: --my-scroller;
    }

    @keyframes rotate-appear {
    	from {
    		rotate: 0deg;
    		top: 0%;
    	}

    	to {
    		rotate: 720deg;
    		top: 100%;
    	}
    }
    ```

Горизонтальная прокрутка страницы управляет анимацией квадрата.

## Ссылки

-   Свойство [`scroll-timeline-axis`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/scroll-timeline-axis) <sup><small>MDN</small></sup>
-   [`scroll-timeline`](scroll-timeline.md)
-   [`scroll-timeline-name`](scroll-timeline-name.md)
