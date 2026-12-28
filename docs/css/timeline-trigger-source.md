---
description: Свойство timeline-trigger-source задаёт шкалу, которая будет запускать анимацию при прокрутке. Свойство экспериментальное.
---

# timeline-trigger-source

Свойство **`timeline-trigger-source`** задаёт шкалу, которая будет запускать анимацию при прокрутке. Свойство экспериментальное.

## Синтаксис

```css
/* Ключевые слова */
timeline-trigger-source: none;
timeline-trigger-source: auto;

/* Именованная шкала */
timeline-trigger-source: --my-timeline;

/* Анонимная шкала прогресса прокрутки */
timeline-trigger-source: scroll();
timeline-trigger-source: scroll(x root);

/* Анонимная шкала прогресса видимости */
timeline-trigger-source: view();
timeline-trigger-source: view(inline);
timeline-trigger-source: view(x 200px auto);

/* Несколько источников */
timeline-trigger-source: view(), none, --my-timeline;
timeline-trigger-source: scroll(x), auto, scroll(y root);

/* Общие значения */
timeline-trigger-source: inherit;
timeline-trigger-source: initial;
timeline-trigger-source: revert;
timeline-trigger-source: revert-layer;
timeline-trigger-source: unset;
```

### Значения

`none`

: У триггера элемента нет источника: он не связан ни с какой шкалой, и анимация не выполняется.

`auto`

: Источник триггера — шкала документа по умолчанию, основанная на времени, `DocumentTimeline`. Это значение по умолчанию.

`<dashed-ident>`

: Элемент создаёт триггер анимации при прокрутке как именованную шкалу прогресса видимости.

`scroll()`

: Элемент создаёт триггер анимации при прокрутке как анонимную шкалу прогресса прокрутки.

`view()`

: Элемент создаёт триггер анимации при прокрутке как анонимную шкалу прогресса видимости.

## Описание

Свойство `timeline-trigger-source` задаёт шкалу триггера, которая будет управлять анимацией при прокрутке.

Например:

```css
.trigger {
	timeline-trigger-name: --my-trigger;
	timeline-trigger-source: view();
}
```

Полученная шкала `ViewTimeline` отслеживает положение элемента `.trigger` вдоль блочной оси ближайшего прокручиваемого предка. Триггер активируется и деактивируется, когда отслеживаемый элемент прокручивается до определённых положений внутри области прокрутки. По умолчанию при `timeline-trigger-source: view()` активация происходит, когда отслеживаемый элемент начинает входить в область прокрутки, а деактивация — когда он полностью её покидает.

Анимируемый элемент можно запустить этим триггером, указав имя [`timeline-trigger-name`](timeline-trigger-name.md) в свойстве [`animation-trigger`](animation-trigger.md). Значение `animation-trigger` — список через запятую, где каждый элемент содержит имя триггера и одно или два ключевых слова `animation-action`.

```css
.animated {
	animation: rotate 3s infinite linear both;
	animation-trigger: --my-trigger play-once;
}
```

Анимируемый элемент и элемент, создающий триггер, могут совпадать. В этом случае анимируемый элемент создаёт собственный триггер:

```css
.animatedAndTrigger {
	animation: rotate 3s infinite linear both;
	animation-trigger: --my-trigger play-once;

	timeline-trigger-name: --my-trigger;
	timeline-trigger-source: view();
}
```

Свойство `timeline-trigger-source` вместе с `timeline-trigger-name`, [`timeline-trigger-activation-range`](timeline-trigger-activation-range.md) и [`timeline-trigger-active-range`](timeline-trigger-active-range.md) также можно задать сокращением [`timeline-trigger`](timeline-trigger.md).

### Типы источников триггера

Чтобы создать запускаемую анимацию, задайте `timeline-trigger-source` одним из трёх основных типов значений:

-   Функция `view()` ссылается на анонимный триггер шкалы прогресса видимости. Он создаётся на ближайшем прокручиваемом предке элемента, который создаёт триггер. Так можно запускать анимацию, когда элемент (или другой элемент) достигает определённого смещения прокрутки в области прокрутки, и останавливать её (или выполнять другое действие), когда он достигает другого смещения.

    ```css
    timeline-trigger-name: --t;
    timeline-trigger-source: view();
    ```

-   Функция `scroll()` ссылается на анонимный триггер шкалы прогресса прокрутки. Его можно создать на корневом элементе или на ближайшем прокручиваемом предке элемента, который создаёт триггер. Так можно запускать анимацию, когда элемент (или другой элемент) достигает абсолютного смещения прокрутки (например, прокручивается вверх на `600px`), и останавливать её при другом смещении.

    ```css
    timeline-trigger-name: --t;
    timeline-trigger-source: scroll();
    timeline-trigger-activation-range: 600px;
    ```

-   `<dashed-ident>` ссылается на именованную шкалу прогресса видимости или именованную шкалу прогресса прокрутки. Для этого на элементе, который создаёт триггер, задают [`view-timeline-name`](view-timeline-name.md) или [`scroll-timeline-name`](scroll-timeline-name.md), а затем ссылаются на это имя в `timeline-trigger-source`:

    ```css
    view-timeline-name: --my-timeline;
    timeline-trigger-source: --my-timeline;
    ```

Шкалы прогресса прокрутки обычно менее полезны для анимаций, запускаемых прокруткой, чем шкалы прогресса видимости. Чаще нужно, чтобы анимация начиналась при смещении относительно области прокрутки, а не после произвольного объёма прокрутки, когда на маленьких экранах анимация может запуститься вне видимой области.

### Другие значения

Свойство `timeline-trigger-source` также можно задать ключевым словом `auto` или `none`. Оба дают анимацию, которая не запускается прокруткой, но их действие различается.

-   Значение по умолчанию `auto` задаёт источником триггера шкалу документа по умолчанию, основанную на времени, `DocumentTimeline`. Анимации, применённые к элементу, запускаются при загрузке страницы.
-   Значение `none` означает, что у триггера нет источника, поэтому анимации, применённые к элементу, не проигрываются вовсе.

### Несколько источников

Если в одном свойстве `timeline-trigger-source` указано несколько значений через запятую, они применяются к триггерам в порядке имён `timeline-trigger-name`. Если число триггеров и значений не совпадает, они применяются так же, как несколько значений свойств анимации.

Например, если имён несколько, а источник один, он применяется ко всем именам. Если источников два, они циклически повторяются, пока у всех имён не будет источника.

```css
timeline-trigger-name: --my-trigger, --my-other-trigger, --another-trigger;
timeline-trigger-source: view(), --my-source;
```

В этом случае первое имя использует источник `view()`, второе — `--my-source`. Третье имя снова использует `view()`.

## Спецификации

-   [CSS Animation Triggers Level 1](https://drafts.csswg.org/animation-triggers-1/#propdef-timeline-trigger-source)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.timeline-trigger-source"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="animated">I am animated</div>
    <p>Прокрутите страницу, чтобы увидеть, как запускается анимация.</p>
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

Когда любая часть `.trigger` появляется в области прокрутки, анимация запускается; когда элемент полностью покидает область прокрутки у любого края, анимация ставится на паузу.

## Ссылки

-   Свойство [`timeline-trigger-source`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/timeline-trigger-source) <sup><small>MDN</small></sup>
-   [`timeline-trigger-name`](timeline-trigger-name.md)
-   [`timeline-trigger-activation-range`](timeline-trigger-activation-range.md)
-   [`timeline-trigger-active-range`](timeline-trigger-active-range.md)
-   [`timeline-trigger`](timeline-trigger.md)
-   [`animation-trigger`](animation-trigger.md)
-   [`trigger-scope`](trigger-scope.md)
-   [`view-timeline-name`](view-timeline-name.md)
-   [`scroll-timeline-name`](scroll-timeline-name.md)
