---
description: Псевдоэлемент ::picker() находит часть выбора элемента, например выпадающий список настраиваемого select.
---

# ::picker()

Псевдоэлемент **`::picker()`** находит часть выбора элемента, например выпадающий список настраиваемого элемента [`<select>`](../html/select.md).

## Синтаксис

```css
::picker(<ident>) {
	/* ... */
}
```

### Значения

`ident`

: Строка, которая указывает элемент, чей список выбора нужно найти. Доступно значение `select` — выпадающий список настраиваемых элементов `<select>`.

## Описание

Псевдоэлемент `::picker()` находит всплывающую часть элемента формы, которая появляется, чтобы выбрать значение. Он доступен, только если у исходного элемента есть список выбора и задано базовое оформление значением `base-select` свойства [`appearance`](appearance.md).

Селектор `::picker(select)` находит всех потомков настраиваемого `<select>`, кроме первого дочернего `<button>`. Браузер группирует этих потомков и показывает их как список выбора. Первый дочерний `<button>` — кнопка, которая открывает список.

Так можно оформить всё содержимое списка как единое целое: изменить рамку, анимировать появление и скрытие или задать другое положение.

### Поведение всплывающего списка

У `<select>` и списка выбора автоматически назначается неявная связь инициатора и всплывающего элемента, как в Popover API.

### Якорное позиционирование списка

Из той же неявной связи следует неявная якорная привязка: список автоматически связан с `<select>` через якорное позиционирование CSS. Браузер по умолчанию располагает список относительно кнопки, а положение можно изменить. Связанные стили по умолчанию:

```css
inset: auto;
margin: 0;
min-inline-size: anchor-size(self-inline);
min-block-size: 1lh;
max-block-size: stretch;
overflow: auto;
position-area: block-end span-inline-end;
```

Браузер также задаёт запасные варианты [`position-try`](position-try.md), которые переставляют список, если он может выйти за край области просмотра:

```css
position-try-order: most-block-size;
position-try-fallbacks:
	block-start span-inline-end,
	block-end span-inline-start,
	block-start span-inline-start;
```

!!!note "Примечание"

	Чтобы убрать неявную якорную связь и отвязать список от `<select>`, задайте свойству [`position-anchor`](position-anchor.md) списка имя якоря, которого нет в документе, например `--not-an-anchor-name`.

## Спецификации

-   [CSS Form Control Styling Level 1](https://drafts.csswg.org/css-forms-1/#picker-pseudo)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.picker"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <label>
    	Выберите фрукт:
    	<select>
    		<option>яблоко</option>
    		<option>банан</option>
    		<option>груша</option>
    	</select>
    </label>
    ```

=== "CSS"

    ```css
    select,
    ::picker(select) {
    	appearance: base-select;
    }

    ::picker(select) {
    	border: none;
    }
    ```

Чтобы включить настраиваемый список и минимальные базовые стили браузера, и `<select>`, и его список выбора должны получить `appearance: base-select`. После этого можно, например, убрать стандартную чёрную рамку списка.

## Ссылки

-   Псевдоэлемент [`::picker()`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::picker) <sup><small>MDN</small></sup>
-   [`<select>`](../html/select.md)
-   [`appearance`](appearance.md)
-   [`::picker-icon`](picker-icon.md)
-   [`::checkmark`](checkmark.md)
-   [`:open`](open.md)
-   [`:checked`](checked.md)
