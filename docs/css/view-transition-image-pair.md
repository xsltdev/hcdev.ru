---
description: Псевдоэлемент ::view-transition-image-pair() представляет контейнер старого и нового состояний перехода представления.
---

# ::view-transition-image-pair()

Псевдоэлемент **`::view-transition-image-pair()`** представляет контейнер старого и нового состояний перехода представления — до и после перехода.

Во время перехода он входит в дерево связанных псевдоэлементов. Он всегда является потомком [`::view-transition-group()`](view-transition-group.md). Среди потомков у него может быть [`::view-transition-new()`](view-transition-new.md), [`::view-transition-old()`](view-transition-old.md) или оба сразу.

В таблице стилей браузера задано такое оформление по умолчанию:

```css
:root::view-transition-image-pair(*) {
	position: absolute;
	inset: 0;

	animation-duration: inherit;
	animation-fill-mode: inherit;
	animation-delay: inherit;
}
```

Во время перехода таблице стилей перехода задаётся `isolation: isolate`, чтобы потомки могли смешиваться в режимах, отличных от обычного, не влияя на другой визуальный вывод.

## Синтаксис

```css
::view-transition-image-pair([ <pt-name-selector> <pt-class-selector>? ] | <pt-class-selector>) {
	/* ... */
}
```

### Значения

`*`

: Универсальный селектор: находит все группы перехода представления на странице.

`root`

: Заставляет псевдоэлемент совпасть с группой снимков `root` по умолчанию, которую создаёт браузер для перехода всей страницы. В неё входит любой элемент, которому не назначена своя группа через `view-transition-name`.

`<pt-name-selector>`

: Значение `custom-ident`, заданное свойством `view-transition-name`.

`<pt-class-selector>`

: Значение `custom-ident`, заданное свойством `view-transition-class`, с точкой в начале (`.`).

## Спецификации

-   [CSS View Transitions Module Level 1](https://drafts.csswg.org/css-view-transitions/#::view-transition-image-pair)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.view-transition-image-pair"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="card">Карточка</div>
    ```

=== "CSS"

    ```css
    ::view-transition-image-pair(root) {
    	isolation: auto;
    }

    ::view-transition-image-pair(.card) {
    	isolation: isolate;
    }
    ```

## Ссылки

-   Псевдоэлемент [`::view-transition-image-pair()`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::view-transition-image-pair) <sup><small>MDN</small></sup>
-   [`::view-transition-group()`](view-transition-group.md)
-   [`::view-transition-old()`](view-transition-old.md)
-   [`::view-transition-new()`](view-transition-new.md)
