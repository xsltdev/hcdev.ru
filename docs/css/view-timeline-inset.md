---
description: Свойство view-timeline-inset задаёт отступы области прокрутки, в которой субъект именованной шкалы прогресса видимости считается видимым.
---

# view-timeline-inset

Свойство **`view-timeline-inset`** задаёт одно или два значения, которые корректируют положение области прокрутки, в которой субъект анимации _именованной шкалы прогресса видимости_ считается видимым. Иными словами, оно позволяет задать начальный и/или конечный отступ (или выступ), который смещает положение шкалы.

Его можно сочетать со свойством [`animation-range`](animation-range.md) и его полными свойствами или использовать вместо них: они задают диапазон привязки анимации вдоль шкалы.

!!!note "Примечание"

	Если скроллер не переполняет контейнер по оси или переполнение скрыто либо обрезано, шкала прогресса прокрутки не создаётся.

Свойства `view-timeline-inset`, [`view-timeline-axis`](view-timeline-axis.md) и [`view-timeline-name`](view-timeline-name.md) также можно задать сокращением [`view-timeline`](view-timeline.md).

## Синтаксис

```css
/* Одно значение */
view-timeline-inset: auto;
view-timeline-inset: 200px;
view-timeline-inset: 20%;

/* Два значения */
view-timeline-inset: 20% auto;
view-timeline-inset: auto 200px;
view-timeline-inset: 20% 200px;
```

### Значения

`auto`

: Используется соответствующее значение [`scroll-padding`](scroll-padding.md) (или эквивалентное полное свойство) для этого края области прокрутки. Если оно не задано (или равно `auto`), значение обычно равно `0`, хотя некоторые браузеры могут выбрать другое значение по умолчанию.

`<length-percentage>`

: Любое допустимое значение длины или процента принимается как отступ или выступ.

-   Если значение положительное, начало или конец анимации сдвигается внутрь области прокрутки на указанную длину или процент.
-   Если значение отрицательное, начало или конец анимации сдвигается за пределы области прокрутки: анимация начнётся до появления элемента в области прокрутки или закончится после того, как он её покинет.

Если указаны два значения, первое задаёт начальный отступ или выступ по соответствующей оси (где начинается анимация), второе — конечный (где анимация заканчивается). Если указано одно значение, начальный и конечный отступы равны ему.

## Спецификации

-   [Scroll-driven Animations](https://drafts.csswg.org/scroll-animations/#view-timeline-inset)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.view-timeline-inset"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="content">
    	<h1>Content</h1>
    	<p>
    		Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod
    		tempor incididunt ut labore et dolore magna aliqua.
    	</p>
    	<p>
    		Dolor sed viverra ipsum nunc aliquet. Sed sed risus pretium quam vulputate
    		dignissim. Tortor aliquam nulla facilisi cras.
    	</p>
    	<div class="subject animation"></div>
    	<p>
    		Adipiscing enim eu turpis egestas pretium aenean pharetra magna ac. Arcu
    		cursus vitae congue mauris rhoncus aenean vel.
    	</p>
    </div>
    ```

=== "CSS"

    ```css
    .subject {
    	width: 300px;
    	height: 200px;
    	margin: 0 auto;
    	background-color: deeppink;
    }

    .content {
    	width: 75%;
    	max-width: 800px;
    	margin: 0 auto;
    }

    p,
    h1 {
    	font-family: "Helvetica", "Arial", sans-serif;
    }

    h1 {
    	font-size: 3rem;
    }

    p {
    	font-size: 1.5rem;
    	line-height: 1.5;
    }

    .animation {
    	view-timeline: --subject-reveal block;
    	view-timeline-inset: 70% -100px;
    	animation-timeline: --subject-reveal;
    	animation-name: appear;
    	animation-fill-mode: both;
    	animation-duration: 1ms; /* Firefox требует это, чтобы применить анимацию */
    }

    @keyframes appear {
    	from {
    		opacity: 0;
    		transform: scaleX(0);
    	}

    	to {
    		opacity: 1;
    		transform: scaleX(1);
    	}
    }
    ```

Прокрутите страницу, чтобы увидеть анимацию субъекта. Значение `view-timeline-inset: 70% -100px` заставляет анимацию начинаться позже и заканчиваться раньше ожидаемого.

## Ссылки

-   Свойство [`view-timeline-inset`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/view-timeline-inset) <sup><small>MDN</small></sup>
-   [`animation-timeline`](animation-timeline.md)
-   [`timeline-scope`](timeline-scope.md)
-   [`view-timeline`](view-timeline.md)
-   [`view-timeline-axis`](view-timeline-axis.md)
-   [`view-timeline-name`](view-timeline-name.md)
-   [`animation-range`](animation-range.md)
-   [`scroll-padding`](scroll-padding.md)
