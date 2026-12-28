---
description: Свойство timeline-trigger-name задаёт идентификаторы триггера анимации, срабатывающего при прокрутке. Свойство экспериментальное.
---

# timeline-trigger-name

Свойство **`timeline-trigger-name`** задаёт идентификаторы триггера анимации, срабатывающего при прокрутке. Свойство экспериментальное.

## Синтаксис

```css
/* Ключевое слово */
timeline-trigger-name: none;

/* Одно имя */
timeline-trigger-name: --my-trigger;
timeline-trigger-name: --my-other-trigger;

/* Несколько имён */
timeline-trigger-name: --my-trigger, --my-other-name;

/* Общие значения */
timeline-trigger-name: inherit;
timeline-trigger-name: initial;
timeline-trigger-name: revert;
timeline-trigger-name: revert-layer;
timeline-trigger-name: unset;
```

### Значения

`none`

: Элемент не определяет триггеры анимации при прокрутке.

`<dashed-ident>`

: Имя триггера шкалы. Можно указать одно или несколько значений через запятую.

## Описание

Свойство `timeline-trigger-name` задаёт одно или несколько имён CSS-триггера анимации при прокрутке. Этот идентификатор используется в значении свойства [`animation-trigger`](animation-trigger.md).

Например:

```css
.trigger {
	timeline-trigger-name: --my-trigger;
	timeline-trigger-source: view();
}
```

Элемент с этими объявлениями создаёт триггер с именем `--my-trigger`. Объявление [`timeline-trigger-source`](timeline-trigger-source.md) нужно, чтобы создать шкалу, которая управляет запуском анимаций; в этом случае значение `view()` создаёт анонимную шкалу прогресса видимости.

Полученная шкала `ViewTimeline` отслеживает положение элемента `.trigger` вдоль блочной оси ближайшего прокручиваемого предка. Триггер активируется и деактивируется, когда отслеживаемый элемент прокручивается до определённых положений внутри области прокрутки.

Любой анимируемый элемент, у которого `animation-trigger` равно `--my-trigger`, будет управляться этим триггером:

```css
.animated {
	animation: rotate 3s infinite linear both;
	animation-trigger: --my-trigger play-once;
}
```

Каждое значение `animation-trigger` включает два или три компонента: `<dashed-ident>` триггера и одно или два ключевых слова `animation-action`, которые задают, что должно произойти при активации и, необязательно, при деактивации. В этом случае анимация проигрывается один раз при активации.

Анимируемый элемент может создать собственный триггер: для этого задайте на нём `timeline-trigger-name` и `animation-trigger` с одним и тем же `<dashed-ident>`:

```css
.animatedAndTrigger {
	animation: rotate 3s infinite linear both;
	animation-trigger: --my-trigger play-once;

	timeline-trigger-name: --my-trigger;
	timeline-trigger-source: view();
}
```

Свойство `timeline-trigger-name` вместе с `timeline-trigger-source`, [`timeline-trigger-activation-range`](timeline-trigger-activation-range.md) и [`timeline-trigger-active-range`](timeline-trigger-active-range.md) также можно задать сокращением [`timeline-trigger`](timeline-trigger.md).

### Несколько имён триггера

В одном значении `timeline-trigger-name` можно указать несколько `<dashed-ident>` через запятую, чтобы к триггеру можно было обращаться по нескольким идентификаторам. Это полезно, когда на страницу попадают несколько компонентов, анимации которых нужно запускать, но у них уже заданы значения `animation-trigger`, которые нельзя изменить.

```css
.trigger {
	timeline-trigger-name: --animation-trigger-1, --animation-trigger-2;
	timeline-trigger-source: view();
}
```

Если одно и то же `<dashed-ident>` указано несколько раз в одном списке `timeline-trigger-name`, триггер определяет только последнее вхождение. Предыдущие не действуют.

Если несколько элементов определяют триггеры с одним и тем же именем, используется триггер последнего элемента в порядке исходного кода, если область видимости не ограничена. Подробнее см. [`trigger-scope`](trigger-scope.md).

## Спецификации

-   [CSS Animation Triggers Level 1](https://drafts.csswg.org/animation-triggers-1/#propdef-timeline-trigger-name)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.timeline-trigger-name"></bndby-browser-compat>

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

Когда любая часть отслеживаемого элемента `.trigger` появляется в области прокрутки, анимация запускается; когда элемент полностью покидает область прокрутки у любого края, анимация ставится на паузу.

## Ссылки

-   Свойство [`timeline-trigger-name`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/timeline-trigger-name) <sup><small>MDN</small></sup>
-   [`animation-trigger`](animation-trigger.md)
-   [`timeline-trigger-source`](timeline-trigger-source.md)
-   [`timeline-trigger-activation-range`](timeline-trigger-activation-range.md)
-   [`timeline-trigger-active-range`](timeline-trigger-active-range.md)
-   [`timeline-trigger`](timeline-trigger.md)
-   [`trigger-scope`](trigger-scope.md)
