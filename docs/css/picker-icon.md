---
description: Псевдоэлемент ::picker-icon находит значок выбора у элементов формы, например стрелку настраиваемого списка select.
---

# ::picker-icon

Псевдоэлемент **`::picker-icon`** находит значок выбора внутри элементов формы, у которых такой значок есть. У настраиваемого [`<select>`](../html/select.md) он находит стрелку, которая указывает вниз, пока список закрыт.

## Синтаксис

```css
::picker-icon {
	/* ... */
}
```

## Описание

Псевдоэлемент доступен, только если у исходного элемента есть список выбора и задано базовое оформление значением `base-select` свойства [`appearance`](appearance.md). Сгенерированный блок появляется после блоков псевдоэлемента `::after`, а значок задаётся таблицей стилей браузера; его можно изменить свойством `content`.

`::picker-icon` позволяет выбрать стрелку на стороне inline-end настраиваемого списка. Это удобно, чтобы изменить цвет или размер значка, поставить другой значок через `content` или SVG либо анимировать его при открытии и закрытии списка.

Сейчас единственный сценарий — значок настраиваемого `<select>`, но в будущем могут появиться и другие.

!!!note "Примечание"

	Псевдоэлемент `::picker-icon` не входит в дерево доступности, поэтому заданное для него содержимое `content` не озвучивается вспомогательными технологиями. Новый значок всё равно должен визуально соответствовать своему назначению.

## Спецификации

-   [CSS Form Control Styling Level 1](https://drafts.csswg.org/css-forms-1/#picker-icon)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.picker-icon"></bndby-browser-compat>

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

    select::picker-icon {
    	color: #999999;
    	transition: 0.4s rotate;
    }

    select:open::picker-icon {
    	rotate: 180deg;
    }
    ```

Чтобы включить настраиваемый список, и `<select>`, и его список выбора должны получить `appearance: base-select`. Затем значку задают цвет и переход, а в открытом состоянии поворачивают на `180deg`.

## Ссылки

-   Псевдоэлемент [`::picker-icon`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::picker-icon) <sup><small>MDN</small></sup>
-   [`<select>`](../html/select.md)
-   [`appearance`](appearance.md)
-   [`::picker()`](picker.md)
-   [`::checkmark`](checkmark.md)
-   [`:open`](open.md)
-   [`:checked`](checked.md)
