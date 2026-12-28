---
description: Правило @starting-style задаёт начальные значения свойств, от которых элемент должен переходить при первом обновлении стиля.
---

# @starting-style

Правило **`@starting-style`** задаёт начальные значения свойств элемента, от которых нужно выполнить переход, когда элемент получает первое обновление стиля, то есть когда он впервые появляется на уже загруженной странице.

## Синтаксис

Правило можно использовать двумя способами.

Как самостоятельный блок с одним или несколькими наборами правил:

```css
@starting-style {
	/* наборы правил */
}
```

Как вложенный блок внутри существующего набора правил:

```css
selector {
	/* существующий набор правил */

	@starting-style {
		/* объявления */
	}
}
```

## Описание

Чтобы избежать неожиданного поведения, переходы CSS по умолчанию не запускаются при первом обновлении стиля элемента и при смене `display` с `none` на другое значение. Чтобы включить такие переходы, нужны правила `@starting-style`: они задают начальные стили для элементов без предыдущего состояния.

`@starting-style` особенно полезен для анимации появления и исчезновения элементов верхнего слоя, например всплывающих элементов и модальных [`<dialog>`](../html/dialog.md), для элементов, которые переключаются в `display: none` и обратно, и для элементов при добавлении в DOM или удалении из него.

!!!note "Примечание"

	`@starting-style` относится только к переходам CSS. При использовании анимаций CSS это правило не нужно.

Для всплывающего элемента конечное состояние может выглядеть так:

```css
[popover]:popover-open {
	opacity: 1;
	transform: scaleX(1);
}
```

Начальные значения можно задать самостоятельным блоком:

```css
@starting-style {
	[popover]:popover-open {
		opacity: 0;
		transform: scaleX(0);
	}
}
```

!!!note "Примечание"

	У `@starting-style` и исходного правила одинаковая специфичность. Чтобы начальные стили применились, поместите `@starting-style` после исходного правила. Если поставить его раньше, исходные стили перекроют начальные.

Те же начальные значения можно вложить в исходное правило:

```css
[popover]:popover-open {
	opacity: 1;
	transform: scaleX(1);

	@starting-style {
		opacity: 0;
		transform: scaleX(0);
	}
}
```

Элемент переходит от стилей `@starting-style`, когда он впервые отрисовывается в DOM или когда `display` меняется с `none` на видимое значение. При обратном переходе стили `@starting-style` уже не используются: элемент переходит к стилям своего обычного состояния. Поэтому переходы «туда» и «обратно» могут отличаться.

## Спецификации

-   [CSS Transitions Module Level 2](https://drafts.csswg.org/css-transitions-2/#defining-before-change-style)

## Поддержка браузерами

<bndby-browser-compat feature="css.at-rules.starting-style"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <button popovertarget="mypopover">Показать всплывающий элемент</button>
    <div popover="auto" id="mypopover">Я всплывающий элемент и должен анимироваться.</div>
    ```

=== "CSS"

    ```css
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

При открытии всплывающий элемент проявляется и растягивается по горизонтали. Свойства `display` и `overlay` добавлены в переход с `allow-discrete`, чтобы элемент оставался видимым на время анимации и не снимался с верхнего слоя слишком рано. Вложенность `&` для псевдоэлементов не поддерживается, поэтому для `::backdrop` используется самостоятельный блок `@starting-style`.

## Ссылки

-   Правило [`@starting-style`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@starting-style) <sup><small>MDN</small></sup>
-   [`:popover-open`](popover-open.md)
-   [`overlay`](overlay.md)
-   [`<dialog>`](../html/dialog.md)
-   [`transition`](transition.md)
