---
description: Псевдокласс :active-view-transition находит корневой элемент документа, пока выполняется переход представления.
---

# :active-view-transition

Псевдокласс **`:active-view-transition`** находит корневой элемент документа, пока переход представления выполняется, и перестаёт совпадать после завершения перехода.

## Синтаксис

```css
:root:active-view-transition ... {
	/* ... */
}
```

## Спецификации

-   [CSS View Transitions Module Level 2](https://drafts.csswg.org/css-view-transitions-2/#the-active-view-transition-pseudo)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.active-view-transition"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <main>
    	<section class="color">
    		<h2>Цвет меняется!</h2>
    	</section>
    	<button id="change-color">Сменить цвет</button>
    </main>
    ```

=== "CSS"

    ```css
    html {
    	--bg: indigo;
    }

    main {
    	display: flex;
    	flex-direction: column;
    	gap: 5px;
    }

    section {
    	background-color: var(--bg);
    	height: 60px;
    	border-radius: 5px;
    	display: flex;
    	justify-content: center;
    	align-items: center;
    }

    ::view-transition-group(root) {
    	animation-duration: 2s;
    }

    h2 {
    	display: none;
    	color: white;
    }

    :root:active-view-transition h2 {
    	display: block;
    }

    :root:active-view-transition button {
    	visibility: hidden;
    }
    ```

=== "JavaScript"

    ```js
    const colors = ["darkred", "darkslateblue", "darkgreen"];
    const colBlock = document.querySelector(".color");
    let count = 0;
    const updateColor = () => {
    	colBlock.style = `--bg: ${colors[count]}`;
    	count = count !== colors.length - 1 ? ++count : 0;
    };
    const changeColor = () => {
    	if (!document.startViewTransition) {
    		updateColor();
    		return;
    	}
    	document.startViewTransition(() => {
    		updateColor();
    	});
    };
    const changeColorButton = document.querySelector("#change-color");
    changeColorButton.addEventListener("click", changeColor);
    changeColorButton.addEventListener("keypress", changeColor);
    ```

Пока переход активен, заголовок `<h2>` показывается, а кнопка скрывается. После завершения перехода эти правила больше не применяются.

## Ссылки

-   Псевдокласс [`:active-view-transition`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:active-view-transition) <sup><small>MDN</small></sup>
-   [`:active-view-transition-type()`](active-view-transition-type.md)
-   [`::view-transition`](view-transition.md)
-   [`@view-transition`](view-transition-at-rule.md)
