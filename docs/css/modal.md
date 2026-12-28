---
description: Псевдокласс :modal находит элемент, который исключает взаимодействие со всем содержимым вне себя, пока это состояние не будет снято.
---

# :modal

Псевдокласс **`:modal`** находит элемент, который находится в состоянии, исключающем взаимодействие с элементами вне него, пока это взаимодействие не будет закрыто. Псевдокласс может совпасть сразу с несколькими элементами, но активным и способным принимать ввод будет только один из них.

## Синтаксис

```css
:modal {
	/* ... */
}
```

## Описание

Примеры элементов, которые блокируют взаимодействие с остальной страницей и совпадают с `:modal`:

-   элемент [`<dialog>`](../html/dialog.md), открытый методом `showModal()`;
-   элемент, совпадающий с [`:fullscreen`](fullscreen.md), если полноэкранный режим запрошен через `requestFullscreen()`.

## Спецификации

-   [HTML Living Standard](https://html.spec.whatwg.org/multipage/semantics-other.html#selector-modal)
-   [Selectors Level 4](https://drafts.csswg.org/selectors/#selectordef-modal)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.modal"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <dialog id="favDialog">
    	<form method="dialog">
    		<p>
    			<label>
    				Любимое животное:
    				<select>
    					<option>Выберите…</option>
    					<option>Артемия</option>
    					<option>Красная панда</option>
    					<option>Паукообразная обезьяна</option>
    				</select>
    			</label>
    		</p>
    		<div>
    			<button>Отмена</button>
    			<button>Подтвердить</button>
    		</div>
    	</form>
    </dialog>
    <p>
    	<button id="showDialog">Показать диалог</button>
    </p>
    ```

=== "CSS"

    ```css
    :modal {
    	border: 5px solid red;
    	background-color: yellow;
    	box-shadow: 3px 3px 10px rgb(0 0 0 / 50%);
    }
    ```

=== "JavaScript"

    ```js
    const showDialog = document.getElementById("showDialog");
    const favDialog = document.getElementById("favDialog");

    showDialog.addEventListener("click", () => {
    	favDialog.showModal();
    });
    ```

Пока диалог открыт как модальный, к нему применяется оформление `:modal`. После закрытия псевдокласс больше не совпадает.

## Ссылки

-   Псевдокласс [`:modal`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:modal) <sup><small>MDN</small></sup>
-   [`:fullscreen`](fullscreen.md)
-   [`<dialog>`](../html/dialog.md)
