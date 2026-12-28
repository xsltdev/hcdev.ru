---
description: Сокращённое свойство timeline-trigger-activation-range задаёт начало и конец диапазона активации триггера анимации при прокрутке. Свойство экспериментальное.
---

# timeline-trigger-activation-range

Сокращённое свойство **`timeline-trigger-activation-range`** задаёт начало и конец диапазона активации триггера анимации, срабатывающего при прокрутке. Свойство экспериментальное.

Свойство является сокращением для [`timeline-trigger-activation-range-start`](timeline-trigger-activation-range-start.md) и [`timeline-trigger-activation-range-end`](timeline-trigger-activation-range-end.md).

## Синтаксис

```css
/* Ключевое слово */
timeline-trigger-activation-range: normal;

/* Только начало диапазона */
/* Только смещение */
timeline-trigger-activation-range: 40%;
timeline-trigger-activation-range: 200px;
/* Только именованная шкала */
timeline-trigger-activation-range: contain;
timeline-trigger-activation-range: entry;
/* Именованная шкала и смещение */
timeline-trigger-activation-range: exit 50%;
timeline-trigger-activation-range: contain 150px;

/* Начало и конец диапазона */
timeline-trigger-activation-range: 20% 80%;
timeline-trigger-activation-range: entry exit;
timeline-trigger-activation-range: normal 20%;
timeline-trigger-activation-range: 20% normal;
/* Смещение только в начале */
timeline-trigger-activation-range: entry 10% 90%;
/* Смещение только в конце */
timeline-trigger-activation-range: 200px exit 300px;
/* Именованная шкала и смещение для начала и конца */
timeline-trigger-activation-range: entry 0% exit 50%;
timeline-trigger-activation-range: contain 100px contain 90%;

/* Несколько диапазонов */
timeline-trigger-activation-range:
	contain,
	entry 0% exit 50%;

/* Общие значения */
timeline-trigger-activation-range: inherit;
timeline-trigger-activation-range: initial;
timeline-trigger-activation-range: revert;
timeline-trigger-activation-range: revert-layer;
timeline-trigger-activation-range: unset;
```

### Значения

Свойство задаётся списком диапазонов анимации, разделённых запятыми. Каждый диапазон состоит из значения `timeline-trigger-activation-range-start` и необязательного значения `timeline-trigger-activation-range-end`.

`<'timeline-trigger-activation-range-start'>`

: Ключевое слово `normal`, длина или процент, имя диапазона шкалы либо имя диапазона шкалы со смещением. Если имя диапазона указано без смещения, смещение по умолчанию равно `0%`.

`<'timeline-trigger-activation-range-end'>`

: Ключевое слово `normal`, длина или процент, имя диапазона шкалы либо имя диапазона шкалы со смещением. Если имя диапазона указано без смещения, смещение по умолчанию равно `100%`.

Проценты относятся к длине именованного диапазона шкалы, если он указан, или к шкале, которую представляет `normal`, если имя не указано.

## Описание

Свойство `timeline-trigger-activation-range` явно задаёт начало или начало и конец диапазона активации триггера. Оно устанавливает и `timeline-trigger-activation-range-start`, и `timeline-trigger-activation-range-end` одним объявлением. Начало и конец задаются как диапазон шкалы, смещение или оба сразу. Смещения начала и конца отсчитываются от начала своих диапазонов. Если указано только начало, конец по умолчанию равен `normal`, то есть `contain 100%` или `scroll 100%` в зависимости от [`timeline-trigger-source`](timeline-trigger-source.md).

Диапазон активации — участок связанной области прокрутки, в котором триггер анимации активируется. Активация происходит, когда отслеживаемый элемент входит в _диапазон активации_, а деактивация — когда он покидает _активный диапазон_.

Значение по умолчанию `normal` задаёт диапазон активации равным именованному диапазону по умолчанию. Этот диапазон зависит от `timeline-trigger-source`: для шкалы прогресса видимости это `cover`, для шкалы прогресса прокрутки — `scroll`. Смещения по умолчанию — `0%` для начала и `100%` для конца. Поэтому `normal` раскрывается в `cover 0% cover 100%` или `scroll 0% scroll 100%`.

Другие значения позволяют задать:

-   Смещения начала и конца от диапазона `normal`. Длина или процент задают смещение от начала шкалы `normal`, которая по умолчанию равна `cover` для источника `view()` и `scroll` для источника `scroll()`. Отрицательные значения расширяют начало и конец и удлиняют диапазон активации. Положительные значения сдвигают начало и конец внутрь и укорачивают его.
-   Конкретные именованные диапазоны. Если указано имя диапазона без смещения, смещение по умолчанию равно `0%` для начала и `100%` для конца. Именованные диапазоны включают `cover`, `contain`, `entry`, `exit`, `entry-crossing`, `exit-crossing` и `scroll`.
-   Смещения от конкретных именованных диапазонов. Если для начала или конца указаны и имя диапазона, и длина или процент, значение задаёт смещение от начала именованного диапазона. Проценты относятся к полной длине указанного диапазона.

В каждом компоненте имя диапазона шкалы должно стоять перед смещением. В следующем примере может показаться, что начало равно `contain`, а конец — `50%`, но это не так. Начало равно `contain 50%`, а конец по умолчанию равен `normal`:

```css
timeline-trigger-activation-range: contain 50%;
```

Чтобы задать начало `contain` и конец `50%`, явно укажите `0%` — смещение начала по умолчанию:

```css
timeline-trigger-activation-range: contain 0% 50%;
```

По умолчанию активный диапазон совпадает с диапазоном активации. Чтобы сделать активный диапазон длиннее, используйте [`timeline-trigger-active-range-start`](timeline-trigger-active-range-start.md) и [`timeline-trigger-active-range-end`](timeline-trigger-active-range-end.md) или сокращение [`timeline-trigger-active-range`](timeline-trigger-active-range.md). Это полезно, когда анимацию нужно запустить в узком диапазоне активации, а триггер оставить активным на более широком участке.

Свойство `timeline-trigger-activation-range` вместе с [`timeline-trigger-name`](timeline-trigger-name.md), `timeline-trigger-source` и `timeline-trigger-active-range` также можно задать сокращением [`timeline-trigger`](timeline-trigger.md).

### Несколько диапазонов

Если в объявлении указано несколько значений через запятую, каждое применяется к триггеру в порядке имён из `timeline-trigger-name`. Если число триггеров и значений не совпадает, они применяются так же, как несколько значений свойств анимации:

-   Если значений диапазона больше, чем имён, лишние значения отбрасываются.
-   Если имён больше, чем диапазонов, значения циклически повторяются, пока у каждого имени не будет диапазона.
-   Если имён несколько, а значение диапазона одно, оно применяется ко всем именам.

## Спецификации

-   [CSS Animation Triggers Level 1](https://drafts.csswg.org/animation-triggers-1/#propdef-timeline-trigger-activation-range)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.timeline-trigger-activation-range"></bndby-browser-compat>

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
    	timeline-trigger-activation-range: entry 50% exit 50%;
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

Анимация начинается, когда `50%` отслеживаемого элемента `.trigger` вошло в область прокрутки с любой стороны, и ставится на паузу, когда `50%` элемента вышло из области прокрутки у любого края.

## Ссылки

-   Свойство [`timeline-trigger-activation-range`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/timeline-trigger-activation-range) <sup><small>MDN</small></sup>
-   [`animation-trigger`](animation-trigger.md)
-   [`timeline-trigger-name`](timeline-trigger-name.md)
-   [`timeline-trigger-source`](timeline-trigger-source.md)
-   [`timeline-trigger-active-range`](timeline-trigger-active-range.md)
-   [`timeline-trigger`](timeline-trigger.md)
-   [`trigger-scope`](trigger-scope.md)
