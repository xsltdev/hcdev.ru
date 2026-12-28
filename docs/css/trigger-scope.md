---
description: Свойство trigger-scope ограничивает область видимости имени триггера анимации при прокрутке поддеревом документа. Свойство экспериментальное.
---

# trigger-scope

Свойство **`trigger-scope`** ограничивает область видимости имени триггера анимации, срабатывающего при прокрутке, поддеревом документа. Свойство экспериментальное.

## Синтаксис

```css
/* Ключевые слова */
trigger-scope: none;
trigger-scope: all;

/* <dashed-ident> */
trigger-scope: --my-trigger;

/* Несколько значений */
trigger-scope: --my-trigger, --another-trigger;

/* Общие значения */
trigger-scope: inherit;
trigger-scope: initial;
trigger-scope: revert;
trigger-scope: revert-layer;
trigger-scope: unset;
```

### Значения

`none`

: Область видимости триггеров не задана. Это значение по умолчанию.

`all`

: Задаёт область видимости так, что _любые_ значения [`timeline-trigger-name`](timeline-trigger-name.md), заданные в поддереве, могут связываться только с анимируемыми элементами того же поддерева.

`<dashed-ident>`

: Имя триггера. Задаёт область видимости так, что указанные значения `timeline-trigger-name`, заданные в поддереве, могут связываться только с анимируемыми элементами того же поддерева.

## Описание

Свойство `trigger-scope` ограничивает область видимости триггера конкретными поддеревьями элементов в анимациях, запускаемых прокруткой.

Имена триггеров, заданные свойством `timeline-trigger-name`, по умолчанию глобальны. Когда анимируемый элемент связывается с именем триггера через свойство [`animation-trigger`](animation-trigger.md), браузер определяет элемент-триггер так:

1.  Он поднимается по дереву предков анимируемого элемента, пока не найдёт предка с `timeline-trigger-name`, совпадающим с именем в `animation-trigger`. Если анимируемый элемент сам является триггером, он находится сразу.
2.  Если подходящий предок-триггер не найден, используется _последний_ элемент в порядке исходного HTML с этим значением `timeline-trigger-name`.
3.  Если элемента с таким `timeline-trigger-name` нет нигде в DOM, анимация не запускается прокруткой: без связанной шкалы она не выполняется.

Если несколько элементов определяют триггеры с одним и тем же именем, для анимируемых элементов используется только последний из них в дереве документа. Обычно это нежелательное поведение.

Свойство `trigger-scope` решает эту проблему, ограничивая область видимости имени триггера поддеревом документа. Триггер виден только элементам того же поддерева и не действует на элементы вне него. Когда `trigger-scope` задан на элементе, а этот элемент или его потомки определены как триггеры, анимируемые элементы связываются с этими триггерами только если они находятся в том же поддереве.

Какие имена триггеров входят в область видимости, зависит от значения `trigger-scope`:

-   `trigger-scope: all` включает в область видимости все имена триггеров.
-   `trigger-scope: --my-trigger, --another-trigger` включает только триггеры с именами `--my-trigger` и/или `--another-trigger`.
-   `trigger-scope: none` означает, что на элементе область видимости триггеров не задана.

## Спецификации

-   [CSS Animation Triggers Level 1](https://drafts.csswg.org/animation-triggers-1/#propdef-trigger-scope)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.trigger-scope"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <section id="one">
    	<div class="animated"></div>
    	<p>Прокрутите страницу: квадрат анимируется, когда виден триггер этой секции.</p>
    	<div class="trigger">Trigger for first animation</div>
    	<p>Дополнительный текст нужен, чтобы страница прокручивалась.</p>
    </section>
    <section id="two">
    	<div class="animated"></div>
    	<p>Вторая секция использует то же имя триггера, но свою область видимости.</p>
    	<div class="trigger">Trigger for second animation</div>
    	<p>Дополнительный текст нужен, чтобы страница прокручивалась.</p>
    </section>
    <section id="three">
    	<div class="animated"></div>
    	<p>Третья секция тоже ограничена своим поддеревом.</p>
    	<div class="trigger">Trigger for third animation</div>
    	<p>Дополнительный текст нужен, чтобы страница прокручивалась.</p>
    </section>
    ```

=== "CSS"

    ```css
    body {
    	width: 60%;
    	margin: 0 auto;
    	font-size: 1.3rem;
    	font-family: "Helvetica", "Arial";
    }

    section {
    	background: #eeeeee;
    	padding: 10px 20px;
    	margin-top: 20px;
    	trigger-scope: all;
    }

    .animated {
    	width: 50px;
    	height: 50px;
    	background: red;
    	border: 5px solid black;
    	position: fixed;
    	top: 10px;
    	animation-trigger: --t play reset;
    }

    #one .animated {
    	animation: fade-in 1s infinite alternate ease-in;
    	left: 10px;
    }

    #two .animated {
    	animation: color-cycle 1s infinite alternate linear;
    	left: 110px;
    }

    #three .animated {
    	animation: move-up-down 2s infinite linear;
    	left: 210px;
    }

    .trigger {
    	timeline-trigger-name: --t;
    	timeline-trigger-source: view();
    	timeline-trigger-activation-range: contain;
    	padding: 10px;
    	border: 2px solid black;
    	background: black;
    	color: white;
    }

    @keyframes fade-in {
    	from {
    		opacity: 1;
    	}

    	to {
    		opacity: 0;
    	}
    }

    @keyframes color-cycle {
    	from {
    		background: red;
    		scale: 1;
    	}

    	to {
    		background: blue;
    		scale: 2;
    	}
    }

    @keyframes move-up-down {
    	25% {
    		translate: 0 -20px;
    	}

    	75% {
    		translate: 0 20px;
    	}
    }
    ```

Прокрутите пример. Одновременно анимируется один квадрат: каждый квадрат анимируется только когда в области прокрутки виден триггер той же секции. Хотя три триггера имеют одно имя, анимация каждого элемента `.animated` запускается своим триггером. Без `trigger-scope: all` все квадраты начали бы анимироваться вместе, когда станет виден последний триггер `--t`.

## Ссылки

-   Свойство [`trigger-scope`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/trigger-scope) <sup><small>MDN</small></sup>
-   [`animation-trigger`](animation-trigger.md)
-   [`timeline-trigger-name`](timeline-trigger-name.md)
-   [`timeline-trigger-source`](timeline-trigger-source.md)
-   [`timeline-trigger-activation-range`](timeline-trigger-activation-range.md)
-   [`timeline-trigger-active-range`](timeline-trigger-active-range.md)
-   [`timeline-trigger`](timeline-trigger.md)
