---
description: Свойство view-timeline-axis задаёт направление прокрутки именованной шкалы прогресса видимости.
---

# view-timeline-axis

Свойство **`view-timeline-axis`** задаёт направление прокрутки, которое используется именованной шкалой прогресса видимости.

## Синтаксис

```css
/* Логические значения */
view-timeline-axis: block;
view-timeline-axis: inline;

/* Физические значения */
view-timeline-axis: y;
view-timeline-axis: x;

/* Общие значения */
view-timeline-axis: inherit;
view-timeline-axis: initial;
view-timeline-axis: revert;
view-timeline-axis: revert-layer;
view-timeline-axis: unset;
```

### Значения

`<axis>`

: Направление прокрутки, которое использует шкала прогресса видимости. Значение может быть одним из ключевых слов оси: `block`, `inline`, `x` или `y`. Значение по умолчанию — `block`.

## Описание

Свойство `view-timeline-axis` задаёт направление, или `<axis>`, именованных шкал прогресса видимости, основанных на блоке элемента.

По умолчанию анимации CSS `@keyframes` продвигаются по шкале времени. Когда прогресс анимации задаёт шкала прогресса видимости, `view-timeline-axis` указывает направление, которое управляет прогрессом шкалы.

Для шкал прогресса видимости продвижение анимации зависит от видимости элемента, или _субъекта_. Свойство `view-timeline-axis` задаётся на субъекте.

Субъект должен находиться внутри прокручиваемого элемента. Если прокручиваемый элемент не переполняет контейнер по оси или переполнение скрыто либо обрезано, шкала прогресса прокрутки не создаётся.

Свойство `view-timeline-axis` вместе с [`view-timeline-inset`](view-timeline-inset.md) и [`view-timeline-name`](view-timeline-name.md) входит в сокращение [`view-timeline`](view-timeline.md).

## Спецификации

-   [Scroll-driven Animations](https://drafts.csswg.org/scroll-animations/#view-timeline-axis)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.view-timeline-axis"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="content">
    	<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
    	<p>Risus quis varius quam quisque id. Et ligula ullamcorper malesuada.</p>
    	<p>Dolor sed viverra ipsum nunc aliquet. Sed sed risus pretium quam.</p>
    	<p>A erat nam at lectus urna duis convallis convallis.</p>
    	<p>Sagittis aliquam malesuada bibendum arcu vitae elementum.</p>
    	<div class="subject animation"></div>
    	<p>Adipiscing enim eu turpis egestas pretium aenean pharetra magna ac.</p>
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
    	width: 50%;
    	height: 400px;
    	margin-top: 30px;
    	display: flex;
    	flex-flow: column wrap;
    	gap: 10px;
    }

    p {
    	font-family: "Helvetica", "Arial", sans-serif;
    	font-size: 1.3rem;
    	line-height: 1.4;
    }

    .animation {
    	view-timeline-name: --subject-reveal;
    	view-timeline-axis: x;
    	view-timeline-axis: horizontal;
    	animation: appear 1ms linear both;
    	animation-timeline: --subject-reveal;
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

Прокрутите горизонтальную полосу внизу, чтобы увидеть анимацию субъекта. Значение `view-timeline-axis: x` задаёт горизонтальную ось. Объявление `view-timeline-axis: horizontal` оставлено для браузеров, которые поддерживают устаревшие нестандартные значения `horizontal` и `vertical` вместо `x` и `y`.

## Ссылки

-   Свойство [`view-timeline-axis`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/view-timeline-axis) <sup><small>MDN</small></sup>
-   [`animation-timeline`](animation-timeline.md)
-   [`view-timeline`](view-timeline.md)
-   [`view-timeline-inset`](view-timeline-inset.md)
-   [`view-timeline-name`](view-timeline-name.md)
-   Функция `view()` создаёт анонимную шкалу прогресса видимости
