---
description: Свойство animation-range-start задаёт точку на временной шкале, в которой анимация должна начаться.
---

# animation-range-start

Свойство **`animation-range-start`** задаёт точку на временной шкале, в которой анимация должна начаться.

## Синтаксис

```css
/* Ключевое слово или длина/процент */
animation-range-start: normal;
animation-range-start: 20%;
animation-range-start: 100px;

/* Именованный диапазон временной шкалы */
animation-range-start: cover;
animation-range-start: contain;
animation-range-start: cover 20%;
animation-range-start: contain 100px;

/* Несколько значений */
animation-range-start:
	cover 20%,
	contain 100px;

/* Общие значения */
animation-range-start: inherit;
animation-range-start: initial;
animation-range-start: revert;
animation-range-start: revert-layer;
animation-range-start: unset;
```

### Значения

`normal`

: Начало временной шкалы. Это значение по умолчанию.

`<length-percentage>`

: Длина или процент, отсчитываемые от начала временной шкалы.

`<timeline-range-name>`

: Именованный диапазон внутри общей временной шкалы. Диапазон начинается на `0%`.

`<timeline-range-name> <length-percentage>`

: Длина или процент, отсчитываемые от начала указанного именованного диапазона.

## Описание

Допустимые значения: `normal`, `<length-percentage>`, `<timeline-range-name>` или имя диапазона с последующим `<length-percentage>`. Если имя диапазона указано без процента, процент по умолчанию равен `0%`. Подробное описание значений см. в статье [`animation-range`](animation-range.md).

Несколько значений через запятую применяются к анимациям в порядке имён из `animation-name`.

Свойство входит в сокращение [`animation`](animation.md) только как сбрасываемое: сокращение возвращает `animation-range-start` к `normal` и не позволяет задать новое значение. Поэтому при scroll-driven анимациях `animation-range-start` объявляют **после** сокращения `animation`. Начало и конец диапазона можно задать и сокращением [`animation-range`](animation-range.md).

## Спецификации

-   [Scroll-driven Animations](https://drafts.csswg.org/scroll-animations/#animation-range-start)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.animation-range-start"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="content">
    	<h1>Содержимое</h1>
    	<p>Длинный текст, чтобы страница прокручивалась.</p>
    	<div class="animatedElement"></div>
    	<p>Ещё текст после анимируемого элемента.</p>
    </div>
    ```

=== "CSS"

    ```css
    .animatedElement {
    	height: 200px;
    	margin: 0 auto;
    	background-color: deeppink;
    	animation: appear 1ms linear;
    	animation-timeline: scroll();
    	animation-range-start: -25%;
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

Элемент уже частично масштабирован и полупрозрачен к моменту появления в области просмотра, потому что анимация началась раньше.

## Ссылки

-   Свойство [`animation-range-start`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/animation-range-start) <sup><small>MDN</small></sup>
-   [`animation-range`](animation-range.md)
-   [`animation-range-end`](animation-range-end.md)
-   [`animation-timeline`](animation-timeline.md)
