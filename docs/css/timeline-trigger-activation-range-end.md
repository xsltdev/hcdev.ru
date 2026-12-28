---
description: Свойство timeline-trigger-activation-range-end задаёт конец диапазона активации триггера анимации при прокрутке. Свойство экспериментальное.
---

# timeline-trigger-activation-range-end

Свойство **`timeline-trigger-activation-range-end`** задаёт конец диапазона активации триггера анимации, срабатывающего при прокрутке. Свойство экспериментальное.

## Синтаксис

```css
/* Ключевое слово */
timeline-trigger-activation-range-end: normal;

/* <length-percentage> */
timeline-trigger-activation-range-end: 80%;
timeline-trigger-activation-range-end: 400px;

/* Именованный диапазон шкалы */
timeline-trigger-activation-range-end: contain;
timeline-trigger-activation-range-end: exit;

/* Именованная шкала с <length-percentage> */
timeline-trigger-activation-range-end: entry 110%;
timeline-trigger-activation-range-end: contain 600px;

/* Несколько значений конца диапазона */
timeline-trigger-activation-range-end:
	contain,
	entry 100%;

/* Общие значения */
timeline-trigger-activation-range-end: inherit;
timeline-trigger-activation-range-end: initial;
timeline-trigger-activation-range-end: revert;
timeline-trigger-activation-range-end: revert-layer;
timeline-trigger-activation-range-end: unset;
```

### Значения

`normal`

: Значение по умолчанию. Эквивалентно `cover 100%` для источника-шкалы прогресса видимости и `scroll 100%` для шкалы прогресса прокрутки.

`<length-percentage>`

: Смещение в виде длины или процента, отсчитываемое от начала шкалы `normal`. Проценты относятся к длине диапазона шкалы `normal`.

`<timeline-range-name>`

: Конец (`100%`) диапазона `cover`, `contain`, `entry`, `exit`, `entry-crossing`, `exit-crossing` или `scroll`.

`<timeline-range-name> <length-percentage>`

: Смещение в виде длины или процента от начала указанного именованного диапазона шкалы. Проценты относятся к длине именованной шкалы.

## Описание

Свойство `timeline-trigger-activation-range-end` явно задаёт конец диапазона активации триггера как диапазон шкалы, смещение или оба сразу.

Диапазон активации — участок связанной области прокрутки, в котором триггер активируется. Активация происходит, когда отслеживаемый элемент входит в _диапазон активации_, а деактивация — когда он покидает _активный диапазон_.

Значение `normal` задаёт конец диапазона активации равным концу именованного диапазона по умолчанию: `cover 100%` для шкалы прогресса видимости и `scroll 100%` для шкалы прогресса прокрутки.

Другие значения позволяют задать:

-   Смещение от диапазона `normal`. Длина или процент отсчитываются от начала шкалы `normal`. Отрицательные значения расширяют конец и удлиняют диапазон активации. Положительные значения сдвигают конец внутрь и укорачивают его.
-   Конец конкретного именованного диапазона. Имя диапазона задаёт смещение `100%` вдоль `cover`, `contain`, `entry`, `exit`, `entry-crossing`, `exit-crossing` или `scroll`.
-   Смещение от конкретного именованного диапазона. Если указаны и имя диапазона, и длина или процент, конец смещается на указанное расстояние от начала именованного диапазона.

По умолчанию активный диапазон совпадает с диапазоном активации. Свойства [`timeline-trigger-active-range-end`](timeline-trigger-active-range-end.md) и [`timeline-trigger-active-range`](timeline-trigger-active-range.md) позволяют продлить конец активного диапазона и сделать его длиннее диапазона активации. Это полезно, когда анимацию нужно запустить в узком диапазоне, а триггер оставить активным на более широком участке.

Свойство `timeline-trigger-activation-range-end` вместе с [`timeline-trigger-activation-range-start`](timeline-trigger-activation-range-start.md) также можно задать сокращением [`timeline-trigger-activation-range`](timeline-trigger-activation-range.md), которое в свою очередь входит в [`timeline-trigger`](timeline-trigger.md).

### Несколько значений конца диапазона

Если указано несколько значений через запятую, каждое применяется к триггеру в порядке имён из [`timeline-trigger-name`](timeline-trigger-name.md). Если число триггеров и значений не совпадает, они применяются так же, как несколько значений свойств анимации: лишние значения отбрасываются, недостающие циклически повторяются, а одно значение применяется ко всем именам.

## Спецификации

-   [CSS Animation Triggers Level 1](https://drafts.csswg.org/animation-triggers-1/#propdef-timeline-trigger-activation-range-end)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.timeline-trigger-activation-range-end"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="animated">I am animated</div>
    <p>Прокрутите страницу, чтобы увидеть момент активации триггера.</p>
    <p>Дополнительный текст нужен, чтобы страница прокручивалась.</p>
    <div class="trigger">I create the trigger</div>
    <p>Ещё немного текста после элемента-триггера.</p>
    <p>Продолжайте прокрутку, пока триггер не покинет область просмотра.</p>
    ```

=== "CSS"

    ```css
    body {
    	width: 80%;
    	margin: 0 auto;
    	font-family: "Helvetica", "Arial";
    	font-size: 1.3rem;
    }

    div {
    	height: 100px;
    	border: 5px solid black;
    }

    .animated {
    	width: 100px;
    	background: orange;
    	position: fixed;
    	top: 25px;
    	left: 25px;
    	animation: rotate 3s infinite linear;
    	animation-trigger: --t play pause;
    }

    .trigger {
    	background: wheat;
    	timeline-trigger-name: --t;
    	timeline-trigger-source: view();
    	timeline-trigger-activation-range-end: contain 60%;
    }

    @keyframes rotate {
    	from {
    		rotate: 0deg;
    	}

    	to {
    		rotate: 360deg;
    	}
    }
    ```

Если начало диапазона не задано явно, `timeline-trigger-activation-range-start` по умолчанию равно `normal`, в этом случае `cover 0%`. Анимация начинается, когда отслеживаемый элемент `.trigger` впервые становится виден у конечного края области прокрутки, и ставится на паузу, когда он проходит `60%` диапазона `contain`. При прокрутке вниз эффект обращается.

## Ссылки

-   Свойство [`timeline-trigger-activation-range-end`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/timeline-trigger-activation-range-end) <sup><small>MDN</small></sup>
-   [`timeline-trigger-activation-range-start`](timeline-trigger-activation-range-start.md)
-   [`timeline-trigger-activation-range`](timeline-trigger-activation-range.md)
-   [`timeline-trigger-name`](timeline-trigger-name.md)
-   [`timeline-trigger-source`](timeline-trigger-source.md)
-   [`timeline-trigger-active-range`](timeline-trigger-active-range.md)
-   [`timeline-trigger`](timeline-trigger.md)
