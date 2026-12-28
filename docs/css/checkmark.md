---
description: Псевдоэлемент ::checkmark находит галочку внутри выбранного элемента option настраиваемого списка select.
---

# ::checkmark

Псевдоэлемент **`::checkmark`** находит галочку внутри текущего выбранного элемента [`<option>`](../html/option.md) настраиваемого списка [`<select>`](../html/select.md). С его помощью можно показать, какой вариант выбран.

## Синтаксис

```css
::checkmark {
	/* ... */
}
```

## Описание

Псевдоэлемент доступен, только если у исходного элемента есть список выбора и для него задано базовое оформление значением `base-select` свойства [`appearance`](appearance.md). Сгенерированный блок появляется перед блоками псевдоэлемента `::before`. Значок можно изменить свойством `content`.

`::checkmark` полезен, если нужно скрыть галочку, поставить свой значок или сдвинуть её внутри элементов `<option>`.

!!!note "Примечание"

	Псевдоэлемент `::checkmark` не входит в дерево доступности, поэтому заданное для него содержимое `content` не озвучивается вспомогательными технологиями. Новый значок всё равно должен визуально соответствовать своему назначению.

## Спецификации

-   [CSS Form Control Styling Level 1](https://drafts.csswg.org/css-forms-1/#checkmark)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.checkmark"></bndby-browser-compat>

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

    option::checkmark {
    	order: 1;
    	margin-left: auto;
    	content: "☑️";
    }
    ```

Чтобы включить настраиваемый список, и `<select>`, и его список выбора должны получить `appearance: base-select`. В текущих реализациях пункты раскладываются через flexbox, поэтому галочку можно перенести в конец строки значением `order` больше `0` и `margin-left: auto`. Свойство `content` меняет значок.

## Ссылки

-   Псевдоэлемент [`::checkmark`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::checkmark) <sup><small>MDN</small></sup>
-   [`<select>`](../html/select.md)
-   [`appearance`](appearance.md)
-   [`::picker()`](picker.md)
-   [`::picker-icon`](picker-icon.md)
-   [`:open`](open.md)
-   [`:checked`](checked.md)
