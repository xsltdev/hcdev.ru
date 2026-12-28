---
description: Сокращённое свойство timeline-trigger задаёт триггер анимации, срабатывающий при прокрутке. Свойство экспериментальное.
---

# timeline-trigger

Сокращённое свойство **`timeline-trigger`** задаёт на элементе триггер анимации, срабатывающий при прокрутке. Свойство экспериментальное.

Свойство является сокращением для [`timeline-trigger-name`](timeline-trigger-name.md), [`timeline-trigger-source`](timeline-trigger-source.md), [`timeline-trigger-activation-range`](timeline-trigger-activation-range.md) и [`timeline-trigger-active-range`](timeline-trigger-active-range.md).

## Синтаксис

```css
/* Ключевое слово */
timeline-trigger: none;

/* Имя | источник */
timeline-trigger: --t view();
timeline-trigger: --t --my-timeline;

/* Имя | источник | диапазон активации */
timeline-trigger: --t view() contain;
timeline-trigger: --t --my-timeline entry exit 50%;

/* Имя | источник | диапазон активации | активный диапазон */
timeline-trigger: --t view() contain / cover;
timeline-trigger: --t --my-timeline entry / entry exit 50%;

/* Несколько триггеров */
timeline-trigger:
	--t view(),
	--other-trigger --my-timeline entry / entry 50% exit 50%;

/* Общие значения */
timeline-trigger: inherit;
timeline-trigger: initial;
timeline-trigger: revert;
timeline-trigger: revert-layer;
timeline-trigger: unset;
```

### Значения

`none`

: Элемент не создаёт триггер и сбрасывает все четыре полных свойства к значениям по умолчанию.

`<timeline-trigger>`

: Список значений, разделённых пробелами:

-   `<'timeline-trigger-name'>` — имя триггера. По умолчанию `none`.
-   `<'timeline-trigger-source'>` — шкала триггера. По умолчанию `auto`.
-   `<'timeline-trigger-activation-range'>` — диапазон активации. По умолчанию `normal`, что эквивалентно `cover 0% cover 100%` для источника-шкалы прогресса видимости и `0% 100%` для источника-шкалы прогресса прокрутки.
-   `<'timeline-trigger-active-range'>` — активный диапазон, которому предшествует косая черта (`/`). По умолчанию `auto`, то есть то же значение, что и у диапазона активации.

## Описание

Свойство `timeline-trigger` задаёт все полные свойства, нужные для создания CSS-триггера анимации при прокрутке, одним объявлением. Компоненты, которые не указаны в списке значений, получают значения по умолчанию.

### Порядок компонентов

Поскольку некоторые компоненты имеют общие типы значений, порядок важен. Значения нужно указывать в таком порядке:

-   `timeline-trigger-name`
-   `timeline-trigger-source`
-   `timeline-trigger-activation-range`
-   `timeline-trigger-active-range`, которому предшествует косая черта.

Значение `timeline-trigger-active-range` можно указать только вместе со значением `timeline-trigger-activation-range`; два значения разделяются косой чертой (`/`).

Например:

```css
.trigger {
	timeline-trigger: --my-trigger view() entry / contain;
}
```

У элемента с этим объявлением будет:

-   имя `timeline-trigger-name` равное `--my-trigger`;
-   источник `timeline-trigger-source` равный `view()`, который выбирает ближайший прокручиваемый предок элемента для шкалы триггера;
-   диапазон активации `entry`: триггер активируется, когда отслеживаемый элемент входит в диапазон `entry` — от пересечения начальным краем элемента конечного края области прокрутки до пересечения конечным краем элемента конечного края области прокрутки;
-   активный диапазон `contain`: после активации триггер остаётся активным, пока отслеживаемый элемент не покинет диапазон `contain` — диапазон, в котором любая часть элемента видна в области прокрутки.

Чтобы запустить анимацию этим триггером, укажите имя `timeline-trigger-name` в свойстве [`animation-trigger`](animation-trigger.md) анимируемого элемента. Чтобы элемент создавал собственный триггер, задайте на нём и `timeline-trigger`, и `animation-trigger`.

### Значение `none`

Ключевое слово `none` означает, что элемент не создаёт триггер анимации при прокрутке. Задание `none` эквивалентно `none auto normal / normal` и сбрасывает все четыре соответствующих полных свойства к значениям по умолчанию.

## Спецификации

-   [CSS Animation Triggers Level 1](https://drafts.csswg.org/animation-triggers-1/#propdef-timeline-trigger)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.timeline-trigger"></bndby-browser-compat>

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
    	timeline-trigger: --t view() entry / cover;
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

Прокрутите содержимое. Вращение начнётся, когда элемент `.trigger` войдёт в диапазон `entry`: когда он впервые появится у нижнего края области прокрутки. Анимация не остановится, пока `.trigger` полностью не покинет область прокрутки.

## Ссылки

-   Свойство [`timeline-trigger`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/timeline-trigger) <sup><small>MDN</small></sup>
-   [`animation-trigger`](animation-trigger.md)
-   [`timeline-trigger-name`](timeline-trigger-name.md)
-   [`timeline-trigger-source`](timeline-trigger-source.md)
-   [`timeline-trigger-activation-range`](timeline-trigger-activation-range.md)
-   [`timeline-trigger-active-range`](timeline-trigger-active-range.md)
-   [`trigger-scope`](trigger-scope.md)
