---
description: Экспериментальное свойство overlay указывает, отрисовывается ли элемент верхнего слоя, например показанный popover или модальный dialog, именно в верхнем слое.
---

# overlay

Экспериментальное свойство **`overlay`** указывает, отрисовывается ли элемент, попадающий в верхний слой (например, показанный popover или модальный элемент [`<dialog>`](../html/dialog.md)), именно в верхнем слое. Свойство имеет смысл только в списке значений `transition-property` и только если для `transition-behavior` задано `allow-discrete`.

Важно, что `overlay` может задавать только браузер: авторские стили не могут изменить значение `overlay` ни у какого элемента. При этом `overlay` можно добавить в список свойств перехода. Тогда удаление элемента из верхнего слоя откладывается, и его можно анимировать, а не скрывать сразу.

!!!note "Примечание"

	При переходе `overlay` нужно задать `transition-behavior: allow-discrete`, иначе переход не анимируется. Анимации `overlay` отличаются от обычных дискретных анимаций тем, что видимое состояние (`auto`) показывается на протяжении всего перехода, независимо от того, является ли оно начальным или конечным.

## Синтаксис

```css
/* Ключевые слова */
overlay: auto;
overlay: none;

/* Общие значения */
overlay: inherit;
overlay: initial;
overlay: revert;
overlay: revert-layer;
overlay: unset;
```

### Значения

`auto`

: Элемент отрисовывается в верхнем слое, если он в него помещён.

`none`

: Элемент не отрисовывается в верхнем слое.

## Спецификации

-   [CSS Positioned Layout Module Level 4](https://drafts.csswg.org/css-position-4/#overlay)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.overlay"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <button popovertarget="mypopover">Показать popover</button>
    <div popover="auto" id="mypopover">Это popover. Он должен анимироваться.</div>
    ```

=== "CSS"

    ```css
    html {
    	font-family: "Helvetica", "Arial", sans-serif;
    }

    [popover]:popover-open {
    	opacity: 1;
    	transform: scaleX(1);
    }

    [popover] {
    	font-size: 1.2rem;
    	padding: 10px;
    	opacity: 0;
    	transform: scaleX(0);
    	transition:
    		opacity 0.7s,
    		transform 0.7s,
    		overlay 0.7s allow-discrete,
    		display 0.7s allow-discrete;
    }

    @starting-style {
    	[popover]:popover-open {
    		opacity: 0;
    		transform: scaleX(0);
    	}
    }

    [popover]::backdrop {
    	background-color: transparent;
    	transition:
    		display 0.7s allow-discrete,
    		overlay 0.7s allow-discrete,
    		background-color 0.7s;
    }

    [popover]:popover-open::backdrop {
    	background-color: rgb(0 0 0 / 25%);
    }

    @starting-style {
    	[popover]:popover-open::backdrop {
    		background-color: transparent;
    	}
    }
    ```

Свойство `overlay` указано только в списке свойств перехода. Поскольку элемент попадает в верхний слой при показе и убирается из него при скрытии, `overlay` добавляют в список, чтобы удаление из верхнего слоя откладывалось до конца анимации. Для дискретных переходов также нужен `transition-behavior: allow-discrete`. Правило `@starting-style` задаёт начальное состояние входной анимации, а `display` в списке перехода сохраняет элемент видимым на входе и выходе.

## Ссылки

-   Свойство [`overlay`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/overlay) <sup><small>MDN</small></sup>
-   [`transition`](transition.md)
-   [`transition-property`](transition-property.md)
-   [`<dialog>`](../html/dialog.md)
