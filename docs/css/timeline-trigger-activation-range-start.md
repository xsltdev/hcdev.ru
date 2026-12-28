---
description: Свойство timeline-trigger-activation-range-start задаёт начало диапазона активации триггера анимации при прокрутке. Свойство экспериментальное.
---

# timeline-trigger-activation-range-start

Свойство **`timeline-trigger-activation-range-start`** задаёт начало диапазона активации триггера анимации, срабатывающего при прокрутке. Свойство экспериментальное.

## Синтаксис

```css
/* Ключевое слово */
timeline-trigger-activation-range-start: normal;

/* <length-percentage> */
timeline-trigger-activation-range-start: 20%;
timeline-trigger-activation-range-start: 350px;

/* Именованный диапазон шкалы */
timeline-trigger-activation-range-start: cover;
timeline-trigger-activation-range-start: exit;

/* Именованная шкала с <length-percentage> */
timeline-trigger-activation-range-start: entry 40%;
timeline-trigger-activation-range-start: contain -20px;

/* Несколько значений начала диапазона */
timeline-trigger-activation-range-start:
	contain,
	entry -10%;

/* Общие значения */
timeline-trigger-activation-range-start: inherit;
timeline-trigger-activation-range-start: initial;
timeline-trigger-activation-range-start: revert;
timeline-trigger-activation-range-start: revert-layer;
timeline-trigger-activation-range-start: unset;
```

### Значения

`normal`

: Значение по умолчанию. Эквивалентно `cover 0%` для источника-шкалы прогресса видимости и `scroll 0%` для шкалы прогресса прокрутки.

`<length-percentage>`

: Смещение в виде длины или процента, отсчитываемое от начала шкалы `normal`. Проценты относятся к длине диапазона шкалы `normal`.

`<timeline-range-name>`

: Начало (`0%`) диапазона `cover`, `contain`, `entry`, `exit`, `entry-crossing`, `exit-crossing` или `scroll`.

`<timeline-range-name> <length-percentage>`

: Смещение в виде длины или процента от начала указанного именованного диапазона шкалы. Проценты относятся к длине именованной шкалы.

## Описание

Свойство `timeline-trigger-activation-range-start` явно задаёт начало диапазона активации триггера. Значение задаётся как диапазон шкалы, смещение или оба сразу.

Диапазон активации — участок связанной области прокрутки, в котором триггер активируется. Активация происходит, когда отслеживаемый элемент входит в _диапазон активации_, а деактивация — когда он покидает _активный диапазон_.

Значение `normal` задаёт начало диапазона активации равным началу именованного диапазона по умолчанию: `cover 0%` для шкалы прогресса видимости и `scroll 0%` для шкалы прогресса прокрутки.

Другие значения позволяют задать:

-   Смещение от диапазона `normal`. Длина или процент отсчитываются от начала шкалы `normal`. Отрицательные значения расширяют начало и удлиняют диапазон активации. Положительные значения сдвигают начало внутрь и укорачивают его.
-   Начало конкретного именованного диапазона. Имя диапазона задаёт смещение `0%` вдоль `cover`, `contain`, `entry`, `exit`, `entry-crossing`, `exit-crossing` или `scroll`.
-   Смещение от конкретного именованного диапазона. Если указаны и имя диапазона, и длина или процент, начало равно началу именованного диапазона, смещённому на указанное расстояние.

Свойство `timeline-trigger-activation-range-start` вместе с [`timeline-trigger-activation-range-end`](timeline-trigger-activation-range-end.md) также можно задать сокращением [`timeline-trigger-activation-range`](timeline-trigger-activation-range.md), которое в свою очередь входит в [`timeline-trigger`](timeline-trigger.md).

### Несколько значений начала диапазона

Если указано несколько значений через запятую, каждое применяется к триггеру в порядке имён из [`timeline-trigger-name`](timeline-trigger-name.md). Если число триггеров и значений не совпадает, они применяются так же, как несколько значений свойств анимации: лишние значения отбрасываются, недостающие циклически повторяются, а одно значение применяется ко всем именам.

## Спецификации

-   [CSS Animation Triggers Level 1](https://drafts.csswg.org/animation-triggers-1/#propdef-timeline-trigger-activation-range-start)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.timeline-trigger-activation-range-start"></bndby-browser-compat>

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
    	timeline-trigger-activation-range-start: entry 50%;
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

Диапазон `entry` длится от момента, когда элемент-триггер начинает входить в область прокрутки, до момента, когда он полностью вошёл. Значение `entry 50%` задаёт начало диапазона активации на середине этого диапазона, когда `50%` элемента `.trigger` вошло в область прокрутки через её конечный край. Если конец диапазона не задан, он по умолчанию равен `normal`, в этом случае `cover 100%`.

## Ссылки

-   Свойство [`timeline-trigger-activation-range-start`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/timeline-trigger-activation-range-start) <sup><small>MDN</small></sup>
-   [`timeline-trigger-activation-range-end`](timeline-trigger-activation-range-end.md)
-   [`timeline-trigger-activation-range`](timeline-trigger-activation-range.md)
-   [`timeline-trigger-name`](timeline-trigger-name.md)
-   [`timeline-trigger-source`](timeline-trigger-source.md)
-   [`timeline-trigger-active-range`](timeline-trigger-active-range.md)
-   [`timeline-trigger`](timeline-trigger.md)
