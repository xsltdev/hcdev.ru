---
description: Псевдокласс :target-current находит активный маркер прокрутки — тот, к которому сейчас выполнена прокрутка. Псевдокласс экспериментальный.
---

# :target-current

Псевдокласс **`:target-current`** находит активный маркер прокрутки — маркер группы, к которому сейчас выполнена прокрутка. Так можно оформить текущую позицию навигации внутри группы маркеров. Псевдокласс экспериментальный.

!!!note "Примечание"

	Псевдокласс `:target-current` действует только на псевдоэлементы [`::scroll-marker`](scroll-marker.md) и на элементы, назначенные маркерами прокрутки через свойство [`scroll-target-group`](scroll-target-group.md).

## Синтаксис

```css
:target-current {
	/* ... */
}
```

## Спецификации

-   [CSS Overflow Module Level 5](https://drafts.csswg.org/css-overflow-5/#selectordef-target-current)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.target-current"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <ul>
    	<li>Элемент 1</li>
    	<li>Элемент 2</li>
    	<li>Элемент 3</li>
    </ul>
    ```

=== "CSS"

    ```css
    ul {
    	display: flex;
    	overflow-x: auto;
    	scroll-snap-type: x mandatory;
    	scroll-marker-group: after;
    }

    li {
    	flex: 0 0 100%;
    	scroll-snap-align: start;
    }

    li::scroll-marker {
    	content: "";
    	width: 1em;
    	height: 1em;
    	border: 1px solid black;
    }

    ::scroll-marker {
    	background-color: white;
    }

    ::scroll-marker:target-current {
    	background-color: black;
    }
    ```

Маркер текущего элемента карусели заливается чёрным, остальные остаются белыми.

## Ссылки

-   Псевдокласс [`:target-current`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:target-current) <sup><small>MDN</small></sup>
-   [`scroll-marker-group`](scroll-marker-group.md)
-   [`scroll-target-group`](scroll-target-group.md)
-   [`:target-before`](target-before.md)
-   [`:target-after`](target-after.md)
-   [`::scroll-marker`](scroll-marker.md)
-   [`::scroll-marker-group`](scroll-marker-group-pseudo-element.md)
