---
description: Сокращённое свойство animation-range задаёт начало и конец диапазона привязки анимации вдоль её временной шкалы.
---

# animation-range

Сокращённое свойство **`animation-range`** задаёт начало и конец диапазона привязки анимации вдоль её временной шкалы, то есть точки, в которых анимация начинается и заканчивается.

Свойство `animation-range` является сокращением для [`animation-range-start`](animation-range-start.md) и [`animation-range-end`](animation-range-end.md).

## Синтаксис

```css
/* Только начало диапазона */
/* Одно значение */
animation-range: normal;
animation-range: 20%;
animation-range: 100px;
animation-range: cover;
animation-range: contain;
/* Два значения */
animation-range: cover 20%;
animation-range: contain 100px;

/* Начало и конец диапазона */
/* Два значения */
animation-range: normal 25%;
animation-range: 25% normal;
animation-range: 25% 50%;
animation-range: entry exit;
/* Три значения */
animation-range: cover cover 200px;
animation-range: 10% exit 90%;
animation-range: entry 10% 90%;
/* Четыре значения */
animation-range: cover 0% cover 200px;
animation-range: entry 10% exit 100%;

/* Общие значения */
animation-range: inherit;
animation-range: initial;
animation-range: revert;
animation-range: revert-layer;
animation-range: unset;
```

### Значения

Свойство задаётся одним или несколькими диапазонами анимации через запятую. Каждый диапазон состоит из одного–четырёх значений: имени диапазона временной шкалы, `<length-percentage>` и/или ключевого слова `normal`.

`<animation-range-start>`

: Ключевое слово `normal`, `<length-percentage>`, имя диапазона временной шкалы или пара `<timeline-range-name> <length-percentage>`. Если имя диапазона указано без `<length-percentage>`, процент по умолчанию равен `0%`.

`<animation-range-end>`

: Ключевое слово `normal`, `<length-percentage>`, имя диапазона временной шкалы или пара `<timeline-range-name> <length-percentage>`. Если имя диапазона указано без `<length-percentage>`, процент по умолчанию равен `100%`.

## Описание

По умолчанию стили ключевых кадров применяются к элементу только пока он анимируется. Когда именно это происходит, зависит от временной шкалы анимации. Чтобы стили действовали и вне диапазона, задайте [`animation-fill-mode`](animation-fill-mode.md) равным `backwards`, `forwards` или `both`.

Область видимости view progress timeline — участок scrollport, внутри которого целевой элемент именованной шкалы считается видимым. По умолчанию это весь scrollport, но область можно изменить свойством `view-timeline-inset`.

Если указаны два значения, они читаются как начало, затем конец. Значение `normal` равно `0%` для начала и `100%` для конца. Сочетание `normal` с `<length-percentage>` для начала или конца недопустимо.

Если задано только начало:

-   одно `<length-percentage>` или `normal` задаёт начало, а конец неявно равен `normal`;
-   одно имя диапазона без процента применяется и к началу, и к концу, с подразумеваемыми `0%` и `100%`;
-   имя диапазона с процентом задаёт начало, а то же имя с `100%` задаёт конец.

Если указаны два и более значения и это не пара «имя диапазона + процент», начало и конец задаются явно.

Для нескольких анимаций диапазоны перечисляются через запятую и сопоставляются с именами из `animation-name`. Лишние диапазоны игнорируются, недостающие повторяются.

## Спецификации

-   [Scroll-driven Animations](https://drafts.csswg.org/scroll-animations/#animation-range)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.animation-range"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="content">
    	<h1>Содержимое</h1>
    	<p>
    		Длинный текст до анимируемого элемента, чтобы страница прокручивалась.
    	</p>
    	<div class="animatedElement"></div>
    	<p>
    		Длинный текст после анимируемого элемента.
    	</p>
    </div>
    ```

=== "CSS"

    ```css
    .animatedElement {
    	width: 300px;
    	height: 200px;
    	margin: 0 auto;
    	background-color: deeppink;
    	animation: appear 1ms linear;
    	animation-timeline: view();
    	animation-range: entry 10% exit -25%;
    }

    @keyframes appear {
    	from {
    		background-color: rebeccapurple;
    		opacity: 0;
    		transform: scaleX(0);
    	}

    	to {
    		background-color: darkturquoise;
    		opacity: 0.75;
    		transform: scaleX(0.75);
    	}
    }
    ```

Анимация начинается, когда верхняя граница блока проходит `10%` нижней границы контейнера, и заканчивается раньше обычного конца шкалы. Без `animation-fill-mode` после конца диапазона элемент возвращается к исходным стилям.

## Ссылки

-   Свойство [`animation-range`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/animation-range) <sup><small>MDN</small></sup>
-   [`animation-range-start`](animation-range-start.md)
-   [`animation-range-end`](animation-range-end.md)
-   [`animation-timeline`](animation-timeline.md)
-   [`animation-fill-mode`](animation-fill-mode.md)
