---
description: Сокращённое свойство timeline-trigger-active-range задаёт активный диапазон триггера анимации при прокрутке. Свойство экспериментальное.
---

# timeline-trigger-active-range

Сокращённое свойство **`timeline-trigger-active-range`** задаёт активный диапазон триггера анимации, срабатывающего при прокрутке. Свойство экспериментальное.

Свойство является сокращением для [`timeline-trigger-active-range-start`](timeline-trigger-active-range-start.md) и [`timeline-trigger-active-range-end`](timeline-trigger-active-range-end.md).

## Синтаксис

```css
/* Ключевые слова */
timeline-trigger-active-range: normal;
timeline-trigger-active-range: auto;

/* Только начало диапазона */
/* Только смещение */
timeline-trigger-active-range: 10%;
timeline-trigger-active-range: 40px;
/* Только именованная шкала */
timeline-trigger-active-range: cover;
/* Именованная шкала и смещение */
timeline-trigger-active-range: exit -10%;
timeline-trigger-active-range: contain 50px;

/* Начало и конец диапазона */
timeline-trigger-active-range: entry exit;
/* Смещение только в начале */
timeline-trigger-active-range: 10% normal;
timeline-trigger-active-range: 100px contain;
timeline-trigger-active-range: entry 10% contain;
/* Смещение только в конце */
timeline-trigger-active-range: normal exit-crossing 90%;
timeline-trigger-active-range: auto 10%;
timeline-trigger-active-range: contain contain 90%;
/* Смещение для начала и конца */
timeline-trigger-active-range: 5% 95%;
timeline-trigger-active-range: 200px exit 600px;
timeline-trigger-active-range: entry 10% 90%;
/* Именованная шкала и смещение для начала и конца */
timeline-trigger-active-range: entry 0% exit 50%;
timeline-trigger-active-range: contain 100px contain 90%;

/* Несколько диапазонов */
timeline-trigger-active-range:
	cover,
	entry -5% exit 50%;

/* Общие значения */
timeline-trigger-active-range: inherit;
timeline-trigger-active-range: initial;
timeline-trigger-active-range: revert;
timeline-trigger-active-range: revert-layer;
timeline-trigger-active-range: unset;
```

### Значения

Свойство задаётся списком диапазонов анимации, разделённых запятыми. Каждый диапазон состоит из значения `timeline-trigger-active-range-start` и необязательного значения `timeline-trigger-active-range-end`.

`<'timeline-trigger-active-range-start'>`

: Ключевое слово `normal`, ключевое слово `auto`, длина или процент, имя диапазона шкалы либо имя диапазона шкалы со смещением. Если имя диапазона указано без смещения, смещение по умолчанию равно `0%`.

`<'timeline-trigger-active-range-end'>`

: Ключевое слово `normal`, ключевое слово `auto`, длина или процент, имя диапазона шкалы либо имя диапазона шкалы со смещением. Если имя диапазона указано без смещения, смещение по умолчанию равно `100%`.

Проценты относятся к длине именованного диапазона шкалы, если он указан, или к шкале, которую представляет `normal`, если имя не указано.

## Описание

Свойство `timeline-trigger-active-range` явно задаёт начало или начало и конец активного диапазона триггера. Оно устанавливает и `timeline-trigger-active-range-start`, и `timeline-trigger-active-range-end` одним объявлением. Смещения начала и конца отсчитываются от начала своих диапазонов.

_Активный диапазон_ — участок связанной области прокрутки, в котором триггер остаётся активным после активации. Активация происходит, когда отслеживаемый элемент входит в _диапазон активации_, а деактивация — когда он покидает _активный диапазон_. Значение по умолчанию `auto` задаёт активный диапазон равным [`timeline-trigger-activation-range`](timeline-trigger-activation-range.md).

Активный диапазон длиннее диапазона активации полезен, когда анимацию нужно запустить в узком диапазоне, а триггер оставить активным на более широком участке. Триггер деактивируется только когда отслеживаемый элемент покидает активный диапазон.

Значение `normal` задаёт активный диапазон равным именованному диапазону по умолчанию: `cover` для шкалы прогресса видимости и `scroll` для шкалы прогресса прокрутки. Смещения по умолчанию — `0%` и `100%`. Поэтому `normal` раскрывается в `cover 0% cover 100%` или `scroll 0% scroll 100%`.

Другие значения позволяют задать:

-   Смещения начала и конца от диапазона `normal`. Длина или процент отсчитываются от начала шкалы `normal`, которая по умолчанию равна `cover` для источника `view()` и `scroll` для источника `scroll()`. Отрицательные значения расширяют начало и конец и удлиняют активный диапазон. Положительные значения сдвигают начало и конец внутрь и укорачивают его.
-   Конкретные именованные диапазоны. Если указано имя диапазона без смещения, смещение по умолчанию равно `0%` для начала и `100%` для конца. Именованные диапазоны включают `cover`, `contain`, `entry`, `exit`, `entry-crossing`, `exit-crossing` и `scroll`.
-   Смещения от конкретных именованных диапазонов. Если указаны и имя диапазона, и длина или процент, начало и конец смещаются на указанные расстояния вдоль именованных диапазонов.

В каждом компоненте имя диапазона шкалы должно стоять перед смещением. В следующем примере может показаться, что начало равно `contain`, а конец — `50%`, но это не так. Начало равно `contain 50%`, а конец по умолчанию равен `auto`:

```css
timeline-trigger-active-range: contain 50%;
```

Чтобы задать начало `contain` и конец `50%`, явно укажите `0%`:

```css
timeline-trigger-active-range: contain 0% 50%;
```

Заданный активный диапазон должен быть равен диапазону активации или больше него. Начало активного диапазона должно находиться не позже начала диапазона активации, а конец активного диапазона — не раньше конца диапазона активации. Если значение попадает внутрь диапазона активации, оно не действует, и активный диапазон совпадает с диапазоном активации.

Свойство `timeline-trigger-active-range` вместе с [`timeline-trigger-name`](timeline-trigger-name.md), [`timeline-trigger-source`](timeline-trigger-source.md) и `timeline-trigger-activation-range` также можно задать сокращением [`timeline-trigger`](timeline-trigger.md).

### Несколько диапазонов

Если указано несколько значений через запятую, каждое применяется к триггеру в порядке имён из `timeline-trigger-name`. Если число триггеров и значений не совпадает, они применяются так же, как несколько значений свойств анимации: лишние значения отбрасываются, недостающие циклически повторяются, а одно значение применяется ко всем именам.

## Спецификации

-   [CSS Animation Triggers Level 1](https://drafts.csswg.org/animation-triggers-1/#propdef-timeline-trigger-active-range)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.timeline-trigger-active-range"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="animated">I am animated</div>
    <div class="animated longer">I am animated longer</div>
    <p>Прокрутите страницу, чтобы сравнить длительность активности триггеров.</p>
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
    	timeline-trigger-activation-range: contain 25% contain 75%;
    }

    .trigger.longer {
    	timeline-trigger-name: --longer-t;
    	timeline-trigger-active-range: cover 0% cover 100%;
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

Обе анимации начинаются, когда отслеживаемые элементы проходят примерно четверть области прокрутки. Первая анимация ставится на паузу, когда её триггер достигает 75% области прокрутки, а вторая не останавливается, пока её триггер полностью не покинет область прокрутки. Активный диапазон продлевает активность триггера, но не меняет момент активации.

## Ссылки

-   Свойство [`timeline-trigger-active-range`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/timeline-trigger-active-range) <sup><small>MDN</small></sup>
-   [`timeline-trigger-active-range-end`](timeline-trigger-active-range-end.md)
-   [`timeline-trigger-active-range-start`](timeline-trigger-active-range-start.md)
-   [`animation-trigger`](animation-trigger.md)
-   [`timeline-trigger-name`](timeline-trigger-name.md)
-   [`timeline-trigger-source`](timeline-trigger-source.md)
-   [`timeline-trigger-activation-range`](timeline-trigger-activation-range.md)
-   [`timeline-trigger`](timeline-trigger.md)
-   [`trigger-scope`](trigger-scope.md)
