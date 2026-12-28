---
description: Псевдокласс :open находит элемент с открытым и закрытым состояниями, только когда он сейчас открыт.
---

# :open

Псевдокласс **`:open`** находит элемент, у которого есть открытое и закрытое состояния, только когда он сейчас открыт.

## Синтаксис

```css
:open {
	/* ... */
}
```

## Описание

Псевдокласс `:open` находит любой элемент в открытом состоянии, в том числе:

-   [`<details>`](../html/details.md) и [`<dialog>`](../html/dialog.md) в открытом состоянии, то есть с атрибутом `open`. То же можно сделать селектором атрибута: `details[open]`;
-   [`<input>`](../html/input.md), которые показывают интерфейс выбора значения, например `<input type="color">`, пока этот интерфейс открыт;
-   [`<select>`](../html/select.md) с выпадающим списком, пока список открыт. У настраиваемых элементов `<select>` сам список можно выбрать псевдоэлементом [`::picker(select)`](picker.md).

Открытое и закрытое состояния семантические и не обязательно совпадают с видимостью элемента. Например, раскрытый `<details>` считается открытым и совпадает с `details:open`, даже если он скрыт значением `visibility: hidden`.

Элементы с атрибутом `popover` имеют отдельные семантические состояния «показан» и «скрыт», которые могут сочетаться с открытым и закрытым состояниями. Чтобы найти показанный всплывающий элемент, используйте [`:popover-open`](popover-open.md).

## Спецификации

-   [HTML Living Standard](https://html.spec.whatwg.org/multipage/semantics-other.html#selector-open)
-   [Selectors Level 4](https://drafts.csswg.org/selectors/#selectordef-open)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.open"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <details>
    	<summary>Подробности</summary>
    	Здесь находится дополнительное содержимое элемента details.
    </details>
    <hr />

    <label for="pet-select">Выберите питомца:</label>
    <select id="pet-select">
    	<option value="dog">Собака</option>
    	<option value="cat">Кошка</option>
    	<option value="hamster">Хомяк</option>
    </select>
    <hr />

    <label for="start">Дата начала:</label>
    <input type="date" id="start" />
    ```

=== "CSS"

    ```css
    details:open > summary {
    	background-color: pink;
    }

    :is(select, input):open {
    	background-color: pink;
    }
    ```

Когда `<details>`, `<select>` или поле даты открыты, соответствующие элементы получают розовый фон.

## Ссылки

-   Псевдокласс [`:open`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:open) <sup><small>MDN</small></sup>
-   [`<details>`](../html/details.md)
-   [`<dialog>`](../html/dialog.md)
-   [`<select>`](../html/select.md)
-   [`<input>`](../html/input.md)
-   [`:popover-open`](popover-open.md)
-   [`:modal`](modal.md)
