---
description: Псевдоэлемент ::view-transition-group() представляет одну группу снимков перехода представления.
---

# ::view-transition-group()

Псевдоэлемент **`::view-transition-group()`** представляет одну группу снимков перехода представления.

Во время перехода он входит в дерево связанных псевдоэлементов. Он всегда является потомком [`::view-transition`](view-transition.md) и содержит [`::view-transition-image-pair()`](view-transition-image-pair.md).

В таблице стилей браузера задано такое оформление по умолчанию:

```css
:root::view-transition-group(*) {
	position: absolute;
	top: 0;
	left: 0;

	animation-duration: 0.25s;
	animation-fill-mode: both;
}
```

По умолчанию выбранные элементы сначала повторяют размер и положение псевдоэлемента [`::view-transition-old()`](view-transition-old.md), а если старого состояния нет — [`::view-transition-new()`](view-transition-new.md).

Если есть и старое, и новое состояние, стили перехода анимируют `width` и `height` этой группы от рамки старого состояния к рамке нового.

!!!note "Примечание"

	Стили перехода представления создаются динамически во время перехода.

Кроме того, трансформация элемента анимируется от экранной трансформации старого состояния к трансформации нового. Эти стили тоже создаются динамически, потому что значения анимируемых свойств определяются в момент начала перехода.

## Синтаксис

```css
::view-transition-group([ <pt-name-selector> <pt-class-selector>? ] | <pt-class-selector>) {
	/* ... */
}
```

### Значения

`*`

: Универсальный селектор: находит все группы перехода представления на странице.

`root`

: Имя `view-transition-name`, применённое к `:root`, заставляет псевдоэлемент совпасть с группой `root` по умолчанию. Эту группу создаёт браузер для перехода всей страницы. В неё входит любой элемент, которому не назначена своя группа через `view-transition-name`.

`<pt-name-selector>`

: Значение `custom-ident`, заданное свойством `view-transition-name`.

`<pt-class-selector>`

: Значение `custom-ident`, заданное свойством `view-transition-class`, с точкой в начале (`.`).

Специфичность именованного псевдоэлемента перехода равна специфичности селектора типа, кроме случая универсального селектора: тогда специфичность равна нулю.

## Спецификации

-   [CSS View Transitions Module Level 1](https://drafts.csswg.org/css-view-transitions/#::view-transition-group)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.view-transition-group"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="card">Карточка</div>
    ```

=== "CSS"

    ```css
    ::view-transition-group(embed-container) {
    	animation-duration: 0.3s;
    	animation-timing-function: ease;
    	z-index: 1;
    }

    ::view-transition-group(.card) {
    	animation-duration: 1s;
    }
    ```

## Ссылки

-   Псевдоэлемент [`::view-transition-group()`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::view-transition-group) <sup><small>MDN</small></sup>
-   [`::view-transition`](view-transition.md)
-   [`::view-transition-image-pair()`](view-transition-image-pair.md)
-   [`::view-transition-old()`](view-transition-old.md)
-   [`::view-transition-new()`](view-transition-new.md)
