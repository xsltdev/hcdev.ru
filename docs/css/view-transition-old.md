---
description: Псевдоэлемент ::view-transition-old() представляет старое состояние перехода представления — статический снимок вида до перехода.
---

# ::view-transition-old()

Псевдоэлемент **`::view-transition-old()`** представляет старое состояние перехода представления — статический снимок старого вида до перехода.

Во время перехода он входит в дерево связанных псевдоэлементов, если есть старое состояние. Он всегда является потомком [`::view-transition-image-pair()`](view-transition-image-pair.md) и никогда не имеет потомков.

Это замещаемый элемент, поэтому им можно управлять свойствами вроде [`object-fit`](object-fit.md) и [`object-position`](object-position.md). Его естественные размеры равны размеру содержимого.

В таблице стилей браузера задано такое оформление по умолчанию:

```css
:root::view-transition-old(*),
:root::view-transition-new(*) {
	position: absolute;
	inset-block-start: 0;
	inline-size: 100%;
	block-size: auto;

	animation-duration: inherit;
	animation-fill-mode: inherit;
	animation-delay: inherit;
}

@keyframes -ua-mix-blend-mode-plus-lighter {
	from {
		mix-blend-mode: plus-lighter;
	}
	to {
		mix-blend-mode: plus-lighter;
	}
}

@keyframes -ua-view-transition-fade-out {
	to {
		opacity: 0;
	}
}
```

!!!note "Примечание"

	Дополнительные стили для анимации `::view-transition-old()` создаются динамически во время перехода.

## Синтаксис

```css
::view-transition-old([ <pt-name-selector> <pt-class-selector>? ] | <pt-class-selector>) {
	/* ... */
}
```

### Значения

`*`

: Универсальный селектор: находит все группы перехода представления на странице.

`root`

: Заставляет псевдоэлемент совпасть с группой снимков `root` по умолчанию, которую создаёт браузер для перехода всей страницы.

`<pt-name-selector>`

: Значение `custom-ident`, заданное свойством `view-transition-name`.

`<pt-class-selector>`

: Значение `custom-ident`, заданное свойством `view-transition-class`, с точкой в начале (`.`).

## Спецификации

-   [CSS View Transitions Module Level 1](https://drafts.csswg.org/css-view-transitions/#::view-transition-old)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.view-transition-old"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <figure>
    	<img src="photo.jpg" alt="Фотография" />
    	<figcaption>Подпись</figcaption>
    </figure>
    ```

=== "CSS"

    ```css
    figcaption {
    	view-transition-name: figure-caption;
    }

    @keyframes grow-x {
    	from {
    		transform: scaleX(0);
    	}
    	to {
    		transform: scaleX(1);
    	}
    }

    @keyframes shrink-x {
    	from {
    		transform: scaleX(1);
    	}
    	to {
    		transform: scaleX(0);
    	}
    }

    ::view-transition-old(figure-caption),
    ::view-transition-new(figure-caption) {
    	height: auto;
    	right: 0;
    	left: auto;
    	transform-origin: right center;
    }

    ::view-transition-old(figure-caption) {
    	animation: 0.25s linear both shrink-x;
    }

    ::view-transition-new(figure-caption) {
    	animation: 0.25s 0.25s linear both grow-x;
    }
    ```

## Ссылки

-   Псевдоэлемент [`::view-transition-old()`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::view-transition-old) <sup><small>MDN</small></sup>
-   [`::view-transition-new()`](view-transition-new.md)
-   [`::view-transition-image-pair()`](view-transition-image-pair.md)
-   [`object-fit`](object-fit.md)
-   [`object-position`](object-position.md)
