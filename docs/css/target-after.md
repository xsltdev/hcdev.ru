---
description: Псевдокласс :target-after находит маркеры прокрутки, которые идут после активного маркера в группе. Псевдокласс экспериментальный.
---

# :target-after

Псевдокласс **`:target-after`** находит маркеры прокрутки, которые идут после активного маркера — того, что сейчас совпадает с [`:target-current`](target-current.md), — внутри группы маркеров прокрутки. Так можно оформить пункты навигации после текущей позиции. Псевдокласс экспериментальный.

!!!note "Примечание"

	Псевдокласс `:target-after` действует только на псевдоэлементы [`::scroll-marker`](scroll-marker.md) и на элементы, назначенные маркерами прокрутки через свойство [`scroll-target-group`](scroll-target-group.md).

## Синтаксис

```css
:target-after {
	/* ... */
}
```

## Спецификации

-   [CSS Overflow Module Level 5](https://drafts.csswg.org/css-overflow-5/#selectordef-target-after)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.target-after"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <nav id="toc">
    	<ol>
    		<li><a href="#intro">Введение</a></li>
    		<li><a href="#ch1">Глава 1</a></li>
    		<li><a href="#ch2">Глава 2</a></li>
    		<li><a href="#ch3">Глава 3</a></li>
    		<li><a href="#ch4">Глава 4</a></li>
    	</ol>
    </nav>
    <section id="intro" class="chapter">
    	<h1>Моя история</h1>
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

    a:target-before {
    	color: gray;
    	text-decoration: line-through;
    }

    a:target-after {
    	text-decoration: underline orange 2px;
    }
    ```

Свойство `scroll-target-group: auto` на `<ol>` делает список контейнером группы маркеров, а браузер определяет, какая ссылка `<a>` сейчас активна. Текущая ссылка становится красной, предыдущие — серыми и зачёркнутыми, следующие получают оранжевое подчёркивание.

## Ссылки

-   Псевдокласс [`:target-after`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:target-after) <sup><small>MDN</small></sup>
-   [`:target-before`](target-before.md)
-   [`:target-current`](target-current.md)
-   [`scroll-marker-group`](scroll-marker-group.md)
-   [`scroll-target-group`](scroll-target-group.md)
-   [`::scroll-marker`](scroll-marker.md)
-   [`::scroll-marker-group`](scroll-marker-group-pseudo-element.md)
