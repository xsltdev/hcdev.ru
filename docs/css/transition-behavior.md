---
description: Свойство transition-behavior указывает, запускать ли переходы для свойств с дискретным поведением анимации.
---

# transition-behavior

Свойство **`transition-behavior`** указывает, будут ли запускаться переходы для свойств, у которых анимация дискретная.

## Синтаксис

```css
/* Ключевые слова */
transition-behavior: allow-discrete;
transition-behavior: normal;

/* Общие значения */
transition-behavior: inherit;
transition-behavior: initial;
transition-behavior: revert;
transition-behavior: revert-layer;
transition-behavior: unset;
```

### Значения

`allow-discrete`

: Переходы будут запускаться на элементе для свойств с дискретной анимацией.

`normal`

: Переходы _не_ будут запускаться на элементе для свойств с дискретной анимацией.

## Описание

Свойство `transition-behavior` имеет смысл только вместе с другими свойствами перехода, прежде всего [`transition-property`](transition-property.md) и [`transition-duration`](transition-duration.md): переход не происходит, если свойства не анимируются в течение ненулевого интервала времени.

```css
.card {
	transition-property: opacity, display;
	transition-duration: 0.25s;
	transition-behavior: allow-discrete;
}

.card.fade-out {
	opacity: 0;
	display: none;
}
```

Значение `transition-behavior` можно включить в сокращённое объявление [`transition`](transition.md). Если в сокращении используются все свойства или они подразумеваются, значение `allow-discrete` не влияет на обычные анимируемые свойства. Следующий CSS эквивалентен полным объявлениям выше:

```css
.card {
	transition: all 0.25s;
	transition: all 0.25s allow-discrete;
}

.card.fade-out {
	opacity: 0;
	display: none;
}
```

В этом фрагменте свойство `transition` указано дважды. Первое объявление не содержит `allow-discrete`: так обеспечивается поддержка в браузерах, которые ещё не понимают `transition-behavior`, и остальные свойства карточки всё равно переходят.

### Дискретное поведение анимации

Свойства с дискретной анимацией обычно переключаются между двумя значениями на середине перехода.

Исключение — анимация к `display: none` или `content-visibility: hidden` либо от них. В этом случае браузер переключает значения так, чтобы содержимое оставалось видимым на протяжении всей длительности анимации.

Например:

-   При анимации `display` от `none` к `block` (или другому видимому значению `display`) значение переключается на `block` в момент `0%` длительности, чтобы элемент был виден всё время.
-   При анимации `display` от `block` (или другого видимого значения) к `none` значение переключается на `none` в момент `100%` длительности, чтобы элемент был виден всё время.

## Спецификации

-   [CSS Transitions Module Level 2](https://drafts.csswg.org/css-transitions-2/#transition-behavior-property)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.transition-behavior"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <button popovertarget="mypopover">Show the popover</button>
    <div popover="auto" id="mypopover">I'm a Popover! I should animate.</div>
    ```

=== "CSS"

    ```css
    html {
    	font-family: "Helvetica", "Arial", sans-serif;
    }

    [popover] {
    	font-size: 1.2rem;
    	padding: 10px;
    	opacity: 0;
    	transform: scaleX(0);
    	transition-property: opacity, transform, overlay, display;
    	transition-duration: 0.7s;
    	transition-behavior: allow-discrete;
    }

    [popover]:popover-open {
    	opacity: 1;
    	transform: scaleX(1);
    }

    @starting-style {
    	[popover]:popover-open {
    		opacity: 0;
    		transform: scaleX(0);
    	}
    }
    ```

Всплывающее окно появляется и исчезает с плавным изменением [`opacity`](opacity.md) и [`transform`](transform.md). Свойство `display` нужно, чтобы элемент оставался видимым во время анимации входа и выхода. Свойство [`overlay`](overlay.md) откладывает удаление элемента из верхнего слоя до конца анимации. Правило [`@starting-style`](starting-style.md) задаёт начальное состояние, без которого анимация входа не произошла бы.

## Ссылки

-   Свойство [`transition-behavior`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/transition-behavior) <sup><small>MDN</small></sup>
-   [`overlay`](overlay.md)
-   [`@starting-style`](starting-style.md)
-   [`transition`](transition.md)
-   [`transition-property`](transition-property.md)
-   [`transition-duration`](transition-duration.md)
-   [`display`](display.md)
-   [`content-visibility`](content-visibility.md)
