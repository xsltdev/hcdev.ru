---
description: Свойство view-transition-scope ограничивает обнаружение элементов с view-transition-name и создание снимков перехода представления поддеревом элемента. Свойство экспериментальное.
---

# view-transition-scope

Свойство **`view-transition-scope`** ограничивает обнаружение элементов с заданным [`view-transition-name`](view-transition-name.md) (и, следовательно, создание снимков перехода представления) конкретным поддеревом элемента. Свойство экспериментальное.

## Синтаксис

```css
/* Ключевые слова */
view-transition-scope: none;
view-transition-scope: all;

/* Общие значения */
view-transition-scope: inherit;
view-transition-scope: initial;
view-transition-scope: revert;
view-transition-scope: revert-layer;
view-transition-scope: unset;
```

### Значения

`none`

: Начальное значение. Обнаружение элементов для снимка во время перехода представления не ограничено конкретным поддеревом.

`all`

: Ограничивает обнаружение элементов для снимка во время перехода представления поддеревом элемента, на котором задано это свойство. Учитываются только элементы с `view-transition-name`, отличным от `none`.

## Описание

Во время перехода представления браузер снимает элементы, у которых задано `view-transition-name`, отличное от `none`. Затем эти снимки анимируются CSS-анимациями.

При этом могут возникнуть конфликты имён между элементами, участвующими в переходе представления. Одно и то же `view-transition-name` нельзя задать нескольким элементам: иначе браузер выбрасывает `InvalidStateError` при вызове метода `Element.startViewTransition()`, который запускает переход.

Эту проблему можно решить, задав элементам `view-transition-name: match-element`, чтобы браузер сам назначил уникальные внутренние имена. Но это не сработает, если на странице несколько компонентов из разных источников, которые вы не контролируете. Конфликт имён всё равно может возникнуть.

Свойство `view-transition-scope` позволяет сделать переходы представления самодостаточными. Когда на элементе задано `view-transition-scope: all`, область перехода ограничивается этим элементом и его потомками, что решает описанную проблему.

Когда запускается переход представления, ограниченный элементом, браузер автоматически задаёт `view-transition-scope: all` на корневом элементе перехода, чтобы снимались и анимировались только элементы внутри области перехода.

## Спецификации

-   [CSS View Transitions Module Level 2](https://drafts.csswg.org/css-view-transitions-2/#view-transition-scope-prop)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.view-transition-scope"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <button>Update DOM</button>
    <section>
    	<div class="change-me"><span>I can change</span></div>
    	<div class="change-me">
    		<span>I can change</span>
    		<div class="change-me"><span>I can change</span></div>
    	</div>
    	<div class="change-me"><span>I can change</span></div>
    </section>
    ```

=== "CSS"

    ```css
    body {
    	font: 1.2em / 1.5 sans-serif;
    	width: 50%;
    	max-width: 700px;
    	margin: 0 auto;
    }

    section,
    .change-me {
    	border: 2px solid #666666;
    	padding: 10px;
    }

    section {
    	background-color: orange;
    }

    .change-me {
    	background-color: white;
    	view-transition-name: para-change;
    	view-transition-scope: all;
    }

    ::view-transition-group(para-change) {
    	animation-duration: 1s;
    }
    ```

=== "JavaScript"

    ```js
    const btn = document.querySelector("button");
    const divs = document.querySelectorAll("div");

    function updateDivs() {
    	divs.forEach((div) => {
    		if (div.firstElementChild.textContent === "I can change") {
    			div.firstElementChild.textContent = "I have changed";
    			div.style.color = "white";
    			div.style.backgroundColor = "black";
    		} else {
    			div.firstElementChild.textContent = "I can change";
    			div.style.color = "black";
    			div.style.backgroundColor = "white";
    		}
    	});
    }

    btn.addEventListener("click", handleClick);

    function handleClick(e) {
    	if (!document.startViewTransition) {
    		updateDivs();
    		return;
    	}
    	document.startViewTransition(() => {
    		updateDivs();
    	});
    }
    ```

Нажмите кнопку «Update DOM», чтобы увидеть переход представления. На всех компонентах задано одно и то же `view-transition-name`, а `view-transition-scope: all` изолирует процесс перехода для каждого из них. Если отключить `view-transition-scope: all` и снова обновить DOM, переход не применится, а в консоли появится `InvalidStateError`.

## Ссылки

-   Свойство [`view-transition-scope`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/view-transition-scope) <sup><small>MDN</small></sup>
-   [`view-transition-name`](view-transition-name.md)
-   [`view-transition-class`](view-transition-class.md)
