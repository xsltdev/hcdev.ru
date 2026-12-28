---
description: Свойство view-timeline-name задаёт имена одной или нескольких именованных шкал прогресса видимости, связанных с элементом.
---

# view-timeline-name

Свойство **`view-timeline-name`** задаёт имена одной или нескольких именованных шкал прогресса видимости, связанных с элементом.

## Синтаксис

```css
/* Ключевое слово */
view-timeline-name: none;

/* Пользовательский идентификатор */
view-timeline-name: --custom_name_for_timeline;

/* Несколько идентификаторов */
view-timeline-name: --first_timeline_name, --another_timeline_name;

/* Общие значения */
view-timeline-name: inherit;
view-timeline-name: initial;
view-timeline-name: revert;
view-timeline-name: revert-layer;
view-timeline-name: unset;
```

### Значения

`none`

: У шкалы нет имени. Это значение по умолчанию.

`<dashed-ident>`

: Список пользовательских имён `dashed-ident` через запятую. Все значения `<dashed-ident>` должны начинаться с `--`, чтобы не пересекаться со стандартными ключевыми словами CSS.

## Описание

Свойство `view-timeline-name` задаёт имя шкалы прогресса видимости. Прогресс такой шкалы зависит от изменения видимости элемента, называемого _субъектом_, внутри прокручиваемого элемента, называемого _скроллером_. Свойство `view-timeline-name` задаётся на субъекте. Его также можно задать сокращением [`view-timeline`](view-timeline.md).

Если именованный скроллер субъекта не переполняет контейнер по оси или переполнение скрыто либо обрезано, шкала прогресса прокрутки не создаётся.

После создания имена `<dashed-ident>` можно указать в объявлениях [`animation-timeline`](animation-timeline.md), чтобы задать элемент, который будет анимироваться по мере прогресса шкалы.

## Спецификации

-   [Scroll-driven Animations](https://drafts.csswg.org/scroll-animations/#view-timeline-name)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.view-timeline-name"></bndby-browser-compat>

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
    	view-timeline-name: --subject-reveal;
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

Прокрутите страницу, чтобы увидеть анимацию субъекта: он проявляется и увеличивается, пока движется вверх по документу.

## Ссылки

-   Свойство [`view-timeline-name`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/view-timeline-name) <sup><small>MDN</small></sup>
-   [`animation-timeline`](animation-timeline.md)
-   [`view-timeline`](view-timeline.md)
-   [`timeline-scope`](timeline-scope.md)
