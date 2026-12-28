---
description: Свойство animation-range-end задаёт точку на временной шкале, в которой анимация должна закончиться.
---

# animation-range-end

Свойство **`animation-range-end`** задаёт точку на временной шкале, в которой анимация должна закончиться.

## Синтаксис

```css
/* Ключевое слово или длина/процент */
animation-range-end: normal;
animation-range-end: 80%;
animation-range-end: 700px;

/* Именованный диапазон временной шкалы */
animation-range-end: cover;
animation-range-end: contain;
animation-range-end: cover 80%;
animation-range-end: contain 700px;

/* Несколько значений */
animation-range-end:
	cover 80%,
	contain 700px;

/* Общие значения */
animation-range-end: inherit;
animation-range-end: initial;
animation-range-end: revert;
animation-range-end: revert-layer;
animation-range-end: unset;
```

### Значения

`normal`

: Конец временной шкалы. Это значение по умолчанию.

`<length-percentage>`

: Длина или процент, отсчитываемые от начала временной шкалы.

`<timeline-range-name>`

: Именованный диапазон внутри общей временной шкалы. Диапазон заканчивается на `100%`.

`<timeline-range-name> <length-percentage>`

: Длина или процент, отсчитываемые от начала указанного именованного диапазона.

## Описание

Свойство `animation-range-end` задаёт конец диапазона привязки анимации. Сдвиг этой точки может изменить момент, в который ключевые кадры с прогрессом `100%` достигаются при числе итераций `1`, и уменьшить эффективную длительность анимации.

Если имя диапазона указано без `<length-percentage>`, процент по умолчанию равен `100%`.

Несколько значений через запятую применяются к анимациям в порядке имён из `animation-name`.

Свойство входит в сокращение [`animation`](animation.md) только как сбрасываемое: сокращение возвращает `animation-range-end` к `normal` и не позволяет задать новое значение. Поэтому при scroll-driven анимациях `animation-range-end` объявляют **после** сокращения `animation`. Начало и конец диапазона можно задать и сокращением [`animation-range`](animation-range.md).

## Спецификации

-   [Scroll-driven Animations](https://drafts.csswg.org/scroll-animations/#animation-range-end)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.animation-range-end"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="content">
    	<h1>Содержимое</h1>
    	<p>Длинный текст, чтобы страница прокручивалась.</p>
    	<div class="animatedElement"></div>
    	<p>Ещё текст после анимируемого элемента.</p>
    	<label>
    		<input type="checkbox" /> Добавить
    		<code>animation-fill-mode: forwards;</code>
    	</label>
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
    	animation-range-end: exit 25%;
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

    :has(:checked) ~ .animatedElement {
    	animation-fill-mode: forwards;
    }
    ```

Анимация достигает последнего кадра, когда элемент прошёл около трёх четвертей области просмотра. Без `animation-fill-mode` после этой точки элемент возвращается к исходным стилям.

## Ссылки

-   Свойство [`animation-range-end`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/animation-range-end) <sup><small>MDN</small></sup>
-   [`animation-range`](animation-range.md)
-   [`animation-range-start`](animation-range-start.md)
-   [`animation-timeline`](animation-timeline.md)
