---
description: Псевдоэлемент ::view-transition представляет корень наложения переходов представления, который содержит все группы снимков и располагается поверх остального содержимого страницы.
---

# ::view-transition

Псевдоэлемент **`::view-transition`** представляет корень наложения переходов представления. Он содержит все группы снимков перехода и располагается поверх остального содержимого страницы.

Во время перехода `::view-transition` входит в дерево связанных псевдоэлементов. Это верхний узел дерева, у которого один или несколько потомков [`::view-transition-group()`](view-transition-group.md).

В таблице стилей браузера для `::view-transition` задано такое оформление по умолчанию:

```css
:root::view-transition {
	position: fixed;
	inset: 0;
}
```

Все псевдоэлементы `::view-transition-group()` позиционируются относительно корня перехода представления.

## Синтаксис

```css
::view-transition {
	/* ... */
}
```

## Спецификации

-   [CSS View Transitions Module Level 1](https://drafts.csswg.org/css-view-transitions/#selectordef-view-transition)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.view-transition"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <main>
    	<h1>Страница</h1>
    	<button id="go">Перейти</button>
    </main>
    ```

=== "CSS"

    ```css
    ::view-transition {
    	background-color: rgb(0 0 0 / 25%);
    }
    ```

=== "JavaScript"

    ```js
    document.getElementById("go").addEventListener("click", () => {
    	if (!document.startViewTransition) {
    		return;
    	}
    	document.startViewTransition(() => {
    		document.querySelector("h1").textContent = "Новая страница";
    	});
    });
    ```

Во время перехода корень наложения получает полупрозрачный чёрный фон.

## Ссылки

-   Псевдоэлемент [`::view-transition`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::view-transition) <sup><small>MDN</small></sup>
-   [`::view-transition-group()`](view-transition-group.md)
-   [`@view-transition`](view-transition-at-rule.md)
-   [`:active-view-transition`](active-view-transition.md)
