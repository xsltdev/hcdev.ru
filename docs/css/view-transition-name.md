---
description: Свойство view-transition-name задаёт снимок перехода представления, в котором будут участвовать выбранные элементы.
---

# view-transition-name

Свойство **`view-transition-name`** задаёт снимок перехода представления, в котором будут участвовать выбранные элементы. Так эти элементы можно анимировать отдельно от остальной страницы, которая во время перехода представления использует перекрёстное затухание по умолчанию. Затем для этих элементов можно задать собственные стили анимации.

## Синтаксис

```css
/* Примеры значений <custom-ident> */
view-transition-name: header;
view-transition-name: figure-caption;

/* Ключевые слова */
view-transition-name: none;
view-transition-name: match-element;

/* Общие значения */
view-transition-name: inherit;
view-transition-name: initial;
view-transition-name: revert;
view-transition-name: revert-layer;
view-transition-name: unset;
```

### Значения

`<custom-ident>`

: Идентифицирующее имя, из-за которого выбранный элемент участвует в отдельном снимке, а не в корневом. `<custom-ident>` не может быть `auto`, `match-element`, `none` или общим ключевым словом CSS.

`match-element`

: Браузер автоматически назначает выбранному элементу уникальное имя. Это имя используется, чтобы снять элемент отдельно от всех остальных элементов страницы. Имя внутреннее, его нельзя прочитать из DOM.

`none`

: Выбранный элемент не участвует в отдельном снимке, если только у родителя не задано `view-transition-name`: тогда элемент снимается как часть этого родителя.

## Описание

По умолчанию, когда к веб-приложению применяется переход представления, все изменения интерфейса во время перехода снимаются и анимируются вместе. Это снимок по умолчанию, или `root`. По умолчанию анимация — плавное перекрёстное затухание.

Если во время перехода представления некоторые элементы нужно анимировать иначе, чем снимок `root`, им можно задать другое `view-transition-name`:

```css
figcaption {
	view-transition-name: figure-caption;
}
```

Затем нужные анимации для снимков «до» и «после» задают псевдоэлементами `::view-transition-old()` и `::view-transition-new()`:

```css
::view-transition-old(figure-caption) {
	animation: 0.25s linear both shrink-x;
}

::view-transition-new(figure-caption) {
	animation: 0.25s 0.25s linear both grow-x;
}
```

Если элемент не нужно снимать отдельно, можно задать `view-transition-name: none`:

```css
.dont-animate-me {
	view-transition-name: none;
}
```

Значение `<custom-ident>` свойства `view-transition-name` должно быть уникальным для каждого отрисованного элемента, участвующего в переходе представления. Если у двух отрисованных элементов одновременно одно и то же `view-transition-name`, промис `ViewTransition.ready` отклоняется, и переход пропускается.

### Автоматическое задание значений `view-transition-name`

Иногда в переходе представления нужно отдельно анимировать несколько элементов интерфейса. Так бывает, когда на странице есть список элементов и его нужно переупорядочить. Задавать каждому уникальное имя неудобно, особенно когда элементов много.

Чтобы обойти эту проблему, можно использовать значение `match-element`: браузер сам даст каждому выбранному элементу уникальное внутреннее `view-transition-name`:

```css
li {
	view-transition-name: match-element;
}
```

Поскольку `match-element` назначает автоматические значения `view-transition-name` по идентичности элемента, его можно использовать только для переходов представления внутри одного документа. Автоматически созданные внутренние идентификаторы нельзя перенести на другие элементы или документы.

## Спецификации

-   [CSS View Transitions Module Level 1](https://drafts.csswg.org/css-view-transitions/#view-transition-name-prop)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.view-transition-name"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <figure>
    	<img src="photo.jpg" alt="Фотография" width="400" height="250" />
    	<figcaption>Подпись к изображению</figcaption>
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

    ::view-transition-group(figure-caption) {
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

Большая часть изменений интерфейса анимируется корневым снимком перехода. Элементу `<figcaption>` задано `view-transition-name: figure-caption`, чтобы его можно было анимировать отдельно от остальной страницы. Пользовательская анимация применяется к псевдоэлементам `::view-transition-old(figure-caption)` и `::view-transition-new(figure-caption)`.

## Ссылки

-   Свойство [`view-transition-name`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/view-transition-name) <sup><small>MDN</small></sup>
-   [`view-transition-class`](view-transition-class.md)
-   [`view-transition-scope`](view-transition-scope.md)
