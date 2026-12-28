---
description: Свойство timeline-trigger-active-range-end задаёт конец активного диапазона триггера анимации при прокрутке. Свойство экспериментальное.
---

# timeline-trigger-active-range-end

Свойство **`timeline-trigger-active-range-end`** задаёт конец активного диапазона триггера анимации, срабатывающего при прокрутке. Свойство экспериментальное.

## Синтаксис

```css
/* Ключевые слова */
timeline-trigger-active-range-end: auto;
timeline-trigger-active-range-end: normal;

/* <length-percentage> */
timeline-trigger-active-range-end: 80%;
timeline-trigger-active-range-end: 400px;

/* Именованный диапазон шкалы */
timeline-trigger-active-range-end: contain;
timeline-trigger-active-range-end: exit;

/* Именованная шкала с <length-percentage> */
timeline-trigger-active-range-end: exit -10px;
timeline-trigger-active-range-end: contain 110%;

/* Несколько значений конца диапазона */
timeline-trigger-active-range-end:
	contain 110%,
	exit -10px;

/* Общие значения */
timeline-trigger-active-range-end: inherit;
timeline-trigger-active-range-end: initial;
timeline-trigger-active-range-end: revert;
timeline-trigger-active-range-end: revert-layer;
timeline-trigger-active-range-end: unset;
```

### Значения

`auto`

: Значение свойства [`timeline-trigger-activation-range-end`](timeline-trigger-activation-range-end.md). Это значение по умолчанию.

`normal`

: Конец, или `100%`, диапазона `normal`. Эквивалентно `cover 100%` для источника-шкалы прогресса видимости и `scroll 100%` для шкалы прогресса прокрутки.

`<length-percentage>`

: Длина или процент, отсчитываемые от начала шкалы `normal`. Проценты относятся к длине диапазона шкалы `normal`.

`<timeline-range-name>`

: Конец, или `100%`, диапазона `cover`, `contain`, `entry`, `exit`, `entry-crossing`, `exit-crossing` или `scroll`.

`<timeline-range-name> <length-percentage>`

: Длина или процент, отсчитываемые от начала указанного именованного диапазона шкалы. Проценты относятся к длине именованного диапазона.

## Описание

Свойство `timeline-trigger-active-range-end` явно задаёт конец активного диапазона триггера значением, равным концу диапазона активации или расположенным дальше по шкале, чем [`timeline-trigger-activation-range-end`](timeline-trigger-activation-range-end.md).

_Активный диапазон_ — участок, в котором триггер остаётся активным после активации. Активация происходит, когда отслеживаемый элемент входит в _диапазон активации_, а деактивация — когда он покидает _активный_ диапазон. По умолчанию активный диапазон заканчивается там же, где заканчивается диапазон активации. Это свойство создаёт буферную зону и не даёт триггеру преждевременно сброситься, когда пользователь прокручивает страницу туда и обратно через конечную точку диапазона активации. Триггер становится неактивным только когда отслеживаемый элемент выходит из активного диапазона.

Значение по умолчанию `auto` задаёт тот же именованный диапазон и смещение, что и `timeline-trigger-activation-range-end`. Если значение задано как диапазон шкалы, смещение или оба сразу, конец активного диапазона не зависит от `timeline-trigger-activation-range-end`. Если значение не продлевает конец диапазона активации, оно не действует.

Значение `normal` задаёт конец активного диапазона равным концу именованного диапазона по умолчанию: `cover 100%` для шкалы прогресса видимости (`timeline-trigger-source` задан функцией `view()`) или `scroll 100%` для шкалы прогресса прокрутки (`timeline-trigger-source` задан функцией `scroll()`).

Другие значения позволяют задать:

-   Смещение от диапазона `normal`. Длина или процент отсчитываются от начала шкалы `normal`, которая по умолчанию равна `cover` или `scroll`. Отрицательные значения расширяют конец и удлиняют активный диапазон. Положительные значения сдвигают конец внутрь и укорачивают его.
-   Конец конкретного именованного диапазона. Имя диапазона задаёт смещение `100%` от начала `cover`, `contain`, `entry`, `exit`, `entry-crossing`, `exit-crossing` или `scroll`.
-   Смещение от конкретного именованного диапазона. Если указаны и имя диапазона, и длина или процент, конец смещается на указанное расстояние от начала именованного диапазона.

Если значение задаёт точку раньше конца диапазона активации, используется значение `timeline-trigger-activation-range-end`, как если бы было задано `auto`.

Свойство `timeline-trigger-active-range-end` вместе с [`timeline-trigger-active-range-start`](timeline-trigger-active-range-start.md) также можно задать сокращением [`timeline-trigger-active-range`](timeline-trigger-active-range.md), которое в свою очередь входит в [`timeline-trigger`](timeline-trigger.md).

### Несколько значений конца диапазона

Если указано несколько значений через запятую, они применяются к триггерам в порядке имён из [`timeline-trigger-name`](timeline-trigger-name.md). Если число триггеров и значений не совпадает, они применяются так же, как несколько значений свойств анимации.

Например, если имён несколько, а значение конца одно, оно применяется ко всем именам. Если значений два или больше, они циклически повторяются, пока у каждого триггера не будет конца активного диапазона.

```css
timeline-trigger-name: --my-trigger, --my-other-trigger, --another-trigger;
timeline-trigger-active-range-end:
	110%,
	exit 300px;
```

В этом случае `--my-trigger` использует конец `110%`, `--my-other-trigger` — `exit 300px`. Поскольку имён три, а концов два, значения циклически повторяются, и `--another-trigger` использует `110%`.

## Спецификации

-   [CSS Animation Triggers Level 1](https://drafts.csswg.org/animation-triggers-1/#propdef-timeline-trigger-active-range-end)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.timeline-trigger-active-range-end"></bndby-browser-compat>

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
    	timeline-trigger-activation-range-end: contain 50%;
    }

    .trigger.longer {
    	timeline-trigger-name: --longer-t;
    	timeline-trigger-active-range-end: cover 100%;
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

Обе анимации начинаются, когда отслеживаемые элементы впервые появляются в области просмотра. Одна анимация ставится на паузу, когда триггер достигает `50%` диапазона `contain`. Другая останавливается только когда триггер полностью покидает область просмотра. При прокрутке вниз обе анимации снова запускаются, когда триггеры достигают точки `50%`.

## Ссылки

-   Свойство [`timeline-trigger-active-range-end`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/timeline-trigger-active-range-end) <sup><small>MDN</small></sup>
-   [`timeline-trigger-active-range-start`](timeline-trigger-active-range-start.md)
-   [`timeline-trigger-active-range`](timeline-trigger-active-range.md)
-   [`timeline-trigger-activation-range-start`](timeline-trigger-activation-range-start.md)
-   [`timeline-trigger-name`](timeline-trigger-name.md)
-   [`timeline-trigger-source`](timeline-trigger-source.md)
-   [`timeline-trigger-activation-range`](timeline-trigger-activation-range.md)
-   [`timeline-trigger`](timeline-trigger.md)
