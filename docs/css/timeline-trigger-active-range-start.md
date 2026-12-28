---
description: Свойство timeline-trigger-active-range-start задаёт начало активного диапазона триггера анимации при прокрутке. Свойство экспериментальное.
---

# timeline-trigger-active-range-start

Свойство **`timeline-trigger-active-range-start`** задаёт начало активного диапазона триггера анимации, срабатывающего при прокрутке. Свойство экспериментальное.

## Синтаксис

```css
/* Ключевые слова */
timeline-trigger-active-range-start: auto;
timeline-trigger-active-range-start: normal;

/* <length-percentage> */
timeline-trigger-active-range-start: 10%;
timeline-trigger-active-range-start: 50px;

/* Именованный диапазон шкалы */
timeline-trigger-active-range-start: contain;
timeline-trigger-active-range-start: exit;

/* Именованная шкала с <length-percentage> */
timeline-trigger-active-range-start: entry -5%;
timeline-trigger-active-range-start: contain 100px;

/* Несколько значений начала диапазона */
timeline-trigger-active-range-start:
	contain -10px,
	entry 5%;

/* Общие значения */
timeline-trigger-active-range-start: inherit;
timeline-trigger-active-range-start: initial;
timeline-trigger-active-range-start: revert;
timeline-trigger-active-range-start: revert-layer;
timeline-trigger-active-range-start: unset;
```

### Значения

`auto`

: Значение свойства [`timeline-trigger-activation-range-start`](timeline-trigger-activation-range-start.md). Это значение по умолчанию.

`normal`

: Начало, или `0%`, диапазона `normal`. Эквивалентно `cover 0%` для источника-шкалы прогресса видимости и `scroll 0%` для шкалы прогресса прокрутки.

`<length-percentage>`

: Длина или процент, отсчитываемые от начала шкалы `normal`. Проценты относятся к длине диапазона шкалы `normal`.

`<timeline-range-name>`

: Начало, или `0%`, диапазона `cover`, `contain`, `entry`, `exit`, `entry-crossing`, `exit-crossing` или `scroll`.

`<timeline-range-name> <length-percentage>`

: Длина или процент, отсчитываемые от начала указанного именованного диапазона шкалы. Проценты относятся к длине именованного диапазона.

## Описание

Свойство `timeline-trigger-active-range-start` явно задаёт начало активного диапазона триггера значением, равным началу диапазона активации или расположенным раньше него, чем [`timeline-trigger-activation-range-start`](timeline-trigger-activation-range-start.md).

_Активный диапазон_ — участок, в котором триггер остаётся активным после активации. Активация происходит, когда отслеживаемый элемент входит в _диапазон активации_, а деактивация — когда он покидает _активный диапазон_. По умолчанию активный диапазон начинается там же, где начинается диапазон активации. Это свойство создаёт буферную зону и не даёт триггеру преждевременно сброситься, когда пользователь прокручивает страницу туда и обратно через начальную точку активации. Триггер становится неактивным только когда отслеживаемый элемент выходит из _активного диапазона_.

Значение по умолчанию `auto` задаёт тот же именованный диапазон и смещение, что и `timeline-trigger-activation-range-start`. Если значение задано как диапазон шкалы, смещение или оба сразу, начало активного диапазона не зависит от `timeline-trigger-activation-range-start`. Если начало диапазона не расширяет диапазон активации, оно не действует.

Значение `normal` задаёт начало активного диапазона равным началу именованного диапазона по умолчанию: `cover 0%` для шкалы прогресса видимости (`timeline-trigger-source` задан функцией `view()`) или `scroll 0%` для шкалы прогресса прокрутки (`timeline-trigger-source` задан функцией `scroll()`).

Другие значения позволяют задать:

-   Смещение от диапазона `normal`. Длина или процент отсчитываются от начала шкалы `normal` (`cover` или `scroll`). Отрицательные значения расширяют начало и удлиняют активный диапазон. Положительные значения сдвигают начало внутрь и укорачивают его.
-   Начало конкретного именованного диапазона. Имя диапазона задаёт смещение `0%` вдоль `cover`, `contain`, `entry`, `exit`, `entry-crossing`, `exit-crossing` или `scroll`.
-   Смещение от конкретного именованного диапазона. Если указаны и имя диапазона, и длина или процент, начало смещается на указанное расстояние от начала именованного диапазона.

Свойство `timeline-trigger-active-range-start` вместе с [`timeline-trigger-active-range-end`](timeline-trigger-active-range-end.md) также можно задать сокращением [`timeline-trigger-active-range`](timeline-trigger-active-range.md), которое в свою очередь входит в [`timeline-trigger`](timeline-trigger.md).

### Несколько значений начала диапазона

Если указано несколько значений через запятую, они применяются к триггерам в порядке имён из [`timeline-trigger-name`](timeline-trigger-name.md). Если число триггеров и значений не совпадает, они применяются так же, как несколько значений свойств анимации.

Например, если имён несколько, а значение начала одно, оно применяется ко всем именам. Если значений два или больше, они циклически повторяются, пока у каждого триггера не будет начала активного диапазона.

```css
timeline-trigger-name: --my-trigger, --my-other-trigger, --another-trigger;
timeline-trigger-active-range-start:
	contain,
	entry 5%;
```

В этом случае `--my-trigger` использует начало `contain`, `--my-other-trigger` — `entry 5%`. Поскольку имён три, а начал два, значения циклически повторяются, и `--another-trigger` использует `contain`.

## Спецификации

-   [CSS Animation Triggers Level 1](https://drafts.csswg.org/animation-triggers-1/#propdef-timeline-trigger-active-range-start)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.timeline-trigger-active-range-start"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="animated">I am animated</div>
    <div class="animated longer">I am animated longer</div>
    <p>Прокрутите страницу, чтобы сравнить момент остановки анимаций.</p>
    <p>Дополнительный текст нужен, чтобы страница прокручивалась.</p>
    <section>
    	<div class="trigger">I create the trigger</div>
    	<div class="trigger longer">I create a longer trigger</div>
    </section>
    <p>Ещё немного текста после элементов-триггеров.</p>
    <p>Продолжайте прокрутку, пока триггеры не покинут область просмотра.</p>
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

    .animated.longer {
    	left: 150px;
    	animation-trigger: --longer-t play pause;
    }

    section {
    	display: flex;
    	gap: 20px;
    }

    .trigger {
    	background: wheat;
    	timeline-trigger-name: --t;
    	timeline-trigger-source: view();
    	timeline-trigger-activation-range: contain 50% contain 100%;
    }

    .trigger.longer {
    	timeline-trigger-name: --longer-t;
    	timeline-trigger-active-range-start: contain 0%;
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

При прокрутке вверх обе анимации начинаются, когда отслеживаемые элементы доходят до середины области прокрутки, и останавливаются, когда они начинают покидать верхний край. При последующей прокрутке вниз обе анимации запускаются, когда элементы полностью входят в область прокрутки. Первая анимация ставится на паузу, когда элемент покидает диапазон активации и проходит центр области прокрутки. Вторая не останавливается, пока её триггер не начнёт покидать область прокрутки у нижнего края.

## Ссылки

-   Свойство [`timeline-trigger-active-range-start`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/timeline-trigger-active-range-start) <sup><small>MDN</small></sup>
-   [`timeline-trigger-active-range-end`](timeline-trigger-active-range-end.md)
-   [`timeline-trigger-active-range`](timeline-trigger-active-range.md)
-   [`timeline-trigger-activation-range-end`](timeline-trigger-activation-range-end.md)
-   [`timeline-trigger-name`](timeline-trigger-name.md)
-   [`timeline-trigger-source`](timeline-trigger-source.md)
-   [`timeline-trigger-activation-range`](timeline-trigger-activation-range.md)
-   [`timeline-trigger`](timeline-trigger.md)
