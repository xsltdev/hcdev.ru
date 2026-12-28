---
description: Свойство timeline-scope расширяет область видимости именованной шкалы анимации, чтобы её могли использовать не только прямые потомки элемента.
---

# timeline-scope

Свойство **`timeline-scope`** изменяет область видимости именованной шкалы анимации.

## Синтаксис

```css
/* Ключевые слова */
timeline-scope: all;
timeline-scope: none;

/* Пользовательские имена */
timeline-scope: --custom_name_for_timeline;
timeline-scope: --timeline_name_one, --timeline_name_two;

/* Общие значения */
timeline-scope: inherit;
timeline-scope: initial;
timeline-scope: revert;
timeline-scope: revert-layer;
timeline-scope: unset;
```

### Значения

`none`

: Не меняет область видимости шкалы. Это значение по умолчанию.

`all`

: Задаёт область видимости так, что любые имена шкал, заданные на элементе или в его поддереве, сопоставляются только с элементами того же поддерева.

`<dashed-ident>`

: Одно или несколько имён шкал, объявленных через [`scroll-timeline-name`](scroll-timeline-name.md) или [`view-timeline-name`](view-timeline-name.md), разделённых запятыми. Когда указанные значения `scroll-timeline-name` или `view-timeline-name` заданы на элементе или в его поддереве, они сопоставляются только с элементами того же поддерева.

## Описание

По умолчанию именованная шкала, объявленная через `scroll-timeline-name` или `view-timeline-name`, может управлять анимацией только прямого потомка: на нём задают [`animation-timeline`](animation-timeline.md) с именем шкалы. Это область видимости шкалы по умолчанию.

Значение `timeline-scope` — имя шкалы, определённой на потомке. Оно расширяет область видимости шкалы так, что она включает целевой элемент и его потомков. Иными словами, элемент, на котором задано `timeline-scope`, и все его потомки могут управляться этой шкалой.

Если шкалы с указанным именем нет или их больше одной, создаётся неактивная шкала с этим именем. Свойство `timeline-scope` работает только с именованными шкалами, поэтому его нельзя использовать вместе с анонимными шкалами, которые создают функции `view()` или `scroll()`.

## Спецификации

-   [Scroll-driven Animations](https://drafts.csswg.org/scroll-animations/#propdef-timeline-scope)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.timeline-scope"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="content">
    	<div class="box animation"></div>
    </div>

    <div class="scroller">
    	<div class="long-element"></div>
    </div>
    ```

=== "CSS"

    ```css
    body {
    	margin: 0;
    	height: 100vh;
    	display: flex;
    	timeline-scope: --my-scroller;
    }

    .content,
    .scroller {
    	flex: 1;
    }

    .scroller {
    	overflow: scroll;
    	scroll-timeline-name: --my-scroller;
    	background: deeppink;
    }

    .long-element {
    	height: 2000px;
    }

    .box {
    	width: 100px;
    	height: 100px;
    	border-radius: 10px;
    	background-color: rebeccapurple;
    }

    .animation {
    	animation: rotate-appear 1ms linear;
    	animation-timeline: --my-scroller;
    }

    @keyframes rotate-appear {
    	from {
    		rotate: 0deg;
    		translate: 0;
    	}

    	to {
    		rotate: 720deg;
    		translate: 100%;
    	}
    }
    ```

Прокрутите розовую область, чтобы увидеть анимацию квадрата. Анимируемый элемент не является потомком прокручиваемого элемента: чтобы это работало, область видимости шкалы `--my-scroller` расширена объявлением `timeline-scope: --my-scroller` на `<body>`.

## Ссылки

-   Свойство [`timeline-scope`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/timeline-scope) <sup><small>MDN</small></sup>
-   [`animation-timeline`](animation-timeline.md)
-   [`scroll-timeline`](scroll-timeline.md)
-   [`scroll-timeline-name`](scroll-timeline-name.md)
-   [`view-timeline`](view-timeline.md)
-   [`view-timeline-name`](view-timeline-name.md)
