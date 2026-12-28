---
description: Псевдоэлемент ::part() находит любой элемент внутри теневого дерева, у которого есть совпадающий атрибут part.
---

# ::part()

Псевдоэлемент **`::part()`** находит любой элемент внутри теневого дерева, у которого есть совпадающий атрибут `part`.

```css
custom-element::part(foo) {
	/* Стили для части foo */
}
```

## Синтаксис

```css
::part(<ident>+) {
	/* ... */
}
```

### Значения

`<ident>+`

: Одно или несколько имён частей. Все указанные имена должны присутствовать в значении атрибута `part` элемента теневого дерева.

## Описание

Глобальный атрибут `part` делает элемент теневого дерева видимым для родительского DOM. Имена частей, объявленные этим атрибутом, передаются в псевдоэлемент `::part()`. Так можно применять CSS к элементам теневого дерева снаружи.

Имена частей похожи на классы CSS: у нескольких элементов может быть одно имя, а у одного элемента — несколько имён. Порядок имён в `::part()` не важен: `::part(tab active)` и `::part(active tab)` совпадают одинаково.

`::part()` виден только родительскому DOM. Если теневое дерево вложено, части не видны предкам кроме непосредственного родителя. Атрибут `exportparts` явно экспортирует уже объявленные имена `part` и делает их доступными для оформления выше по дереву.

К `::part()` можно добавлять псевдоклассы, например `::part(label):hover`, но нельзя добавлять структурные псевдоклассы, которые опираются на сведения о дереве, такие как `:empty` и `:last-child`.

К `::part()` можно добавлять другие псевдоэлементы, например `::before`, но нельзя добавлять ещё один `::part()`. Запись `::part(confirm-button)::part(active)` никогда ни с чем не совпадает и не равна `::part(confirm-button active)`, потому что иначе раскрывалось бы больше сведений о структуре, чем задумано.

## Спецификации

-   [CSS Shadow Module Level 1](https://drafts.csswg.org/css-shadow/#part)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.part"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <template id="tabbed-custom-element">
    	<style>
    		*,
    		::before,
    		::after {
    			box-sizing: border-box;
    			padding: 1rem;
    		}

    		:host {
    			display: flex;
    		}
    	</style>
    	<div part="tab active">Вкладка A</div>
    	<div part="tab">Вкладка B</div>
    	<div part="tab">Вкладка C</div>
    </template>

    <tabbed-custom-element></tabbed-custom-element>
    ```

=== "CSS"

    ```css
    tabbed-custom-element::part(tab) {
    	color: blue;
    	border-bottom: transparent solid 4px;
    }

    tabbed-custom-element::part(tab):hover {
    	background-color: black;
    	color: white;
    }

    tabbed-custom-element::part(tab active) {
    	border-color: blue !important;
    }
    ```

=== "JavaScript"

    ```js
    const template = document.querySelector("#tabbed-custom-element");
    globalThis.customElements.define(
    	template.id,
    	class extends HTMLElement {
    		constructor() {
    			super().attachShadow({ mode: "open" }).append(template.content);
    		}
    	},
    );
    ```

## Ссылки

-   Псевдоэлемент [`::part()`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::part) <sup><small>MDN</small></sup>
-   [`:state()`](state.md)
-   [`:host`](host.md)
