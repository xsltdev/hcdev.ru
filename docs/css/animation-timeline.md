---
description: Свойство animation-timeline задаёт временную шкалу, которая управляет ходом CSS-анимации.
---

# animation-timeline

Свойство **`animation-timeline`** задаёт временную шкалу, которая управляет ходом CSS-анимации.

## Синтаксис

```css
/* Ключевые слова */
animation-timeline: none;
animation-timeline: auto;

/* Именованная шкала */
animation-timeline: --timeline_name;

/* Анонимная scroll progress timeline */
animation-timeline: scroll();
animation-timeline: scroll(x root);

/* Анонимная view progress timeline */
animation-timeline: view();
animation-timeline: view(inline);
animation-timeline: view(x 200px auto);

/* Несколько значений */
animation-timeline: --progress-bar-timeline, --carousel-timeline;
animation-timeline: auto, view(20% 80%), none, scroll(inline nearest);

/* Общие значения */
animation-timeline: inherit;
animation-timeline: initial;
animation-timeline: revert;
animation-timeline: revert-layer;
animation-timeline: unset;
```

### Значения

`none`

: Анимация не связана с временной шкалой и не выполняется.

`auto`

: Шкала анимации — шкала документа по умолчанию, `DocumentTimeline`. Это значение по умолчанию.

`scroll()`

: Задаёт корневой элемент, ближайший прокручиваемый контейнер или сам элемент как анонимную scroll progress timeline и при необходимости направление прокрутки.

`view()`

: Задаёт ближайший предок-контейнер прокрутки как анонимную view progress timeline. Можно переопределить ось `baseline` по умолчанию и вставки `auto` в начале и конце.

`<dashed-ident>`

: Имя scroll-driven или view progress timeline, заданное свойствами `scroll-timeline-name` или `view-timeline-name` либо сокращениями `scroll-timeline` или `view-timeline`.

## Описание

Шкала CSS-анимации по умолчанию — временная `DocumentTimeline`. Свойство `animation-timeline` позволяет выбрать именованную или анонимную scroll progress либо view progress timeline, явно указать шкалу документа или отключить шкалу совсем.

-   **`DocumentTimeline`** — шкала документа, которая идёт по времени с момента загрузки. Её выбирает значение `auto` или отсутствие свойства.
-   **Scroll progress timeline** — ход анимации зависит от прокрутки. Именованную шкалу задают через `scroll-timeline-name` или `scroll-timeline`, анонимную — функцией `scroll()`.
-   **View progress timeline** — ход анимации зависит от видимости целевого элемента внутри прокручиваемого контейнера. По умолчанию шкала равна `0%`, когда элемент впервые появляется у одного края, и `100%`, когда его конечный край покидает противоположный край. Именованную шкалу задают через `view-timeline-name` или `view-timeline`, анонимную — функцией `view()`. Анимируемый элемент не обязан совпадать с целевым.
-   **Без шкалы** — значение `none` снимает все шкалы, и анимация не выполняется.

Свойство входит в сокращение [`animation`](animation.md) только как сбрасываемое: сокращение возвращает `animation-timeline` к `auto`. Поэтому при scroll-driven анимациях `animation-timeline` объявляют после `animation`.

Несколько значений через запятую сопоставляются с именами из `animation-name`. Лишние значения игнорируются, недостающие повторяются. Если несколько шкал имеют одно имя и одинаковую специфичность, используется последняя в каскаде. Если шкалы с указанным именем нет, связанная анимация не получает шкалу.

## Спецификации

-   [CSS Animations Level 2](https://drafts.csswg.org/css-animations-2/#animation-timeline)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.animation-timeline"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <article>
    	<section id="none">
    		<div></div>
    	</section>
    	<section id="auto">
    		<div></div>
    	</section>
    	<section id="default">
    		<div></div>
    	</section>
    </article>
    ```

=== "CSS"

    ```css
    article {
    	display: flex;
    	gap: 10px;
    	text-align: center;
    }
    section {
    	background-color: beige;
    	padding: 20px;
    }
    section::after {
    	content: attr(id);
    	display: block;
    }
    div {
    	height: 100px;
    	width: 100px;
    	background-color: magenta;
    	animation: rotate 2s infinite alternate linear;
    }
    @keyframes rotate {
    	to {
    		rotate: 1turn;
    	}
    }

    #none div {
    	animation-timeline: none;
    }
    #auto div {
    	animation-timeline: auto;
    }
    ```

Значение `auto` совпадает с поведением по умолчанию. Значение `none` снимает шкалу, поэтому блок в секции `none` не анимируется.

## Ссылки

-   Свойство [`animation-timeline`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/animation-timeline) <sup><small>MDN</small></sup>
-   [`animation`](animation.md)
-   [`animation-range`](animation-range.md)
-   [`animation-composition`](animation-composition.md)
