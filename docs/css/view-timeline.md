---
description: Сокращённое свойство view-timeline задаёт имя, направление и отступы именованной шкалы прогресса видимости.
---

# view-timeline

Сокращённое свойство **`view-timeline`** задаёт имя, направление и значения отступа именованной шкалы прогресса видимости.

Свойство является сокращением для [`view-timeline-axis`](view-timeline-axis.md), [`view-timeline-inset`](view-timeline-inset.md) и [`view-timeline-name`](view-timeline-name.md).

## Синтаксис

```css
/* Один компонент */
view-timeline: none;
view-timeline: --custom_name_for_timeline;

/* Два компонента */
view-timeline: --custom_name_for_timeline block;
view-timeline: --custom_name_for_timeline y;
view-timeline: none inline;
view-timeline: none x;

/* Три компонента */
view-timeline: --custom_name_for_timeline block auto;
view-timeline: --custom_name_for_timeline block 20% 200px;

/* Общие значения */
view-timeline: inherit;
view-timeline: initial;
view-timeline: revert;
view-timeline: revert-layer;
view-timeline: unset;
```

### Значения

`<view-timeline-name>`

: См. [`view-timeline-name`](view-timeline-name.md). Значение по умолчанию — `none`.

`<view-timeline-inset>`

: См. [`view-timeline-inset`](view-timeline-inset.md). Значение по умолчанию — `auto`.

`<view-timeline-axis>`

: См. [`view-timeline-axis`](view-timeline-axis.md). Значение по умолчанию — `block`.

## Описание

Свойство `view-timeline` задаёт _именованную шкалу прогресса видимости_, прогресс которой зависит от изменения видимости элемента (_субъекта_) внутри прокручиваемого элемента (_скроллера_). Свойство `view-timeline` задаётся на субъекте. Если скроллер не переполняет контейнер по оси или переполнение скрыто либо обрезано, шкала прогресса прокрутки не создаётся.

Видимость субъекта внутри скроллера отслеживается: по умолчанию шкала находится на `0%`, когда субъект впервые становится виден у одного края скроллера, и на `100%`, когда он достигает противоположного края.

Свойство `view-timeline` может содержать три составляющих значения: имя именованной шкалы прогресса видимости, значение оси прокрутки и до двух значений отступа шкалы. Если объявлено одно значение, это `view-timeline-name`. Затем имя указывают в объявлении [`animation-timeline`](animation-timeline.md), чтобы задать элемент, который будет анимироваться по мере прогресса шкалы. Это может быть сам субъект, но не обязательно: можно анимировать другой элемент, пока субъект движется через область прокрутки.

Сокращение `view-timeline` можно применить к контейнеру, чтобы задать комбинацию значений `<view-timeline-name>`, `<view-timeline-inset>` и `<view-timeline-axis>`. Нужно указать хотя бы одно значение. Если указаны все значения, порядок должен быть таким: `<view-timeline-name>`, затем `<view-timeline-axis>` и/или `<view-timeline-inset>`.

Имена в компоненте `<view-timeline-name>` должны быть списком значений `dashed-ident` через запятую (они должны начинаться с `--`) или ключевым словом `none`.

## Спецификации

-   [Scroll-driven Animations](https://drafts.csswg.org/scroll-animations/#view-timeline-shorthand)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.view-timeline"></bndby-browser-compat>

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

Прокрутите страницу, чтобы увидеть анимацию элемента-субъекта: он проявляется и растёт, пока движется вверх по документу.

## Ссылки

-   Свойство [`view-timeline`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/view-timeline) <sup><small>MDN</small></sup>
-   [`animation-timeline`](animation-timeline.md)
-   [`view-timeline-axis`](view-timeline-axis.md)
-   [`view-timeline-inset`](view-timeline-inset.md)
-   [`view-timeline-name`](view-timeline-name.md)
-   [`timeline-scope`](timeline-scope.md)
-   Функция `view()` создаёт анонимную шкалу прогресса видимости
