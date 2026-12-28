---
description: Свойство scroll-target-group указывает, является ли элемент контейнером группы маркеров прокрутки.
---

# scroll-target-group

Свойство **`scroll-target-group`** указывает, является ли элемент контейнером группы маркеров прокрутки. Свойство экспериментальное.

## Синтаксис

```css
/* Ключевые слова */
scroll-target-group: none;
scroll-target-group: auto;

/* Общие значения */
scroll-target-group: inherit;
scroll-target-group: initial;
scroll-target-group: revert;
scroll-target-group: revert-layer;
scroll-target-group: unset;
```

### Значения

`none`

: Элемент не является контейнером группы маркеров прокрутки.

`auto`

: Элемент является контейнером группы маркеров прокрутки.

## Описание

Значение `scroll-target-group: auto` объединяет набор элементов навигации, которые позволяют переходить между фрагментами страницы (например, слайдами карусели или разделами статьи) и подсвечивать текущий видимый фрагмент.

Любые элементы [`<a>`](../html/a.md) с идентификаторами фрагментов внутри такого контейнера автоматически становятся маркерами прокрутки. Якорный элемент, чья цель прокрутки сейчас видна, можно оформить псевдоклассом `:target-current`.

Контейнеры, созданные через `scroll-target-group`, похожи на группы, которые создаёт [`scroll-marker-group`](scroll-marker-group.md), но есть отличия:

-   при `scroll-target-group` разметку контейнера и маркеров задаёт автор; `scroll-marker-group` создаёт псевдоэлементы `::scroll-marker-group` и `::scroll-marker` автоматически;
-   ссылки-маркеры из `scroll-target-group` не получают особой семантики навигации, тогда как маркеры из `scroll-marker-group` получают роли `tablist`/`tab` и позволяют переходить между маркерами стрелками.

## Спецификации

-   [CSS Overflow Module Level 5](https://drafts.csswg.org/css-overflow-5/#scroll-target-group)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.scroll-target-group"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <nav id="toc">
    	<ol>
    		<li><a href="#intro">Введение</a></li>
    		<li><a href="#ch1">Глава 1</a></li>
    		<li><a href="#ch2">Глава 2</a></li>
    	</ol>
    </nav>
    <section id="intro" class="chapter">
    	<h1>История</h1>
    	<p>Текст введения.</p>
    </section>
    <section id="ch1" class="chapter">
    	<h2>Глава 1</h2>
    	<p>Текст первой главы.</p>
    </section>
    <section id="ch2" class="chapter">
    	<h2>Глава 2</h2>
    	<p>Текст второй главы.</p>
    </section>
    ```

=== "CSS"

    ```css
    ol {
    	scroll-target-group: auto;
    }

    :target-current {
    	color: red;
    }
    ```

При прокрутке и при переходе по ссылкам красным выделяется пункт оглавления, соответствующий видимому разделу.

## Ссылки

-   Свойство [`scroll-target-group`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/scroll-target-group) <sup><small>MDN</small></sup>
-   [`scroll-marker-group`](scroll-marker-group.md)
