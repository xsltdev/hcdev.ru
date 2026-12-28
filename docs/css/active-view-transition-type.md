---
description: Функциональный псевдокласс :active-view-transition-type() находит корневой элемент документа, пока выполняется переход представления с одним или несколькими указанными типами.
---

# :active-view-transition-type()

Функциональный псевдокласс **`:active-view-transition-type()`** находит элементы, пока выполняется переход представления с одним или несколькими указанными типами, и перестаёт совпадать после завершения перехода.

```css
html:active-view-transition-type(forwards, backwards) {
	/* ... */
}
```

## Синтаксис

```css
:active-view-transition-type(<custom-ident>#) {
	/* ... */
}
```

### Значения

`<custom-ident>#`

: Один или несколько идентификаторов через запятую. Они задают типы, которые могут быть установлены у активного перехода представления, чтобы селектор совпал.

## Описание

Типы переходов представления позволяют задавать разные сценарии анимации. Их можно установить несколькими способами:

-   для переходов внутри одного документа — в параметре `types` метода `startViewTransition()`;
-   для переходов между документами — в дескрипторе `types` правила [`@view-transition`](view-transition-at-rule.md);
-   во время перехода — через свойство `types` объекта `ViewTransition`.

Объект `ViewTransition` доступен так:

-   для переходов внутри документа его возвращает `startViewTransition()`;
-   для переходов между документами он доступен в свойстве `viewTransition` события `pageswap` на исходящей странице и события `pagereveal` на входящей;
-   в любом контексте его можно получить через `Document.activeViewTransition`.

После установки типов псевдокласс применяют к корневому элементу документа. Список типов через запятую работает как **ИЛИ**: селектор совпадает, если у активного перехода есть хотя бы один из перечисленных типов.

```css
html:active-view-transition-type(forwards, backwards) {
	/* ... */
}
```

Чтобы потребовать все типы сразу, псевдоклассы соединяют в цепочку. Следующий селектор совпадает, только если установлены и `slide`, и `forwards`:

```css
html:active-view-transition-type(slide):active-view-transition-type(forwards) {
	/* ... */
}
```

## Спецификации

-   [CSS View Transitions Module Level 2](https://drafts.csswg.org/css-view-transitions-2/#the-active-view-transition-type-pseudo)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.active-view-transition-type"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p>Это первый фрагмент содержимого.</p>
    <div>
    	<button id="backwards">Назад</button>
    	<button id="forwards">Вперёд</button>
    </div>
    ```

=== "CSS"

    ```css
    html:active-view-transition {
    	:root {
    		view-transition-name: none;
    	}

    	p {
    		view-transition-name: slide;
    	}
    }

    html:active-view-transition-type(forwards) {
    	&::view-transition-old(slide) {
    		animation-name: slide-out-to-left;
    	}

    	&::view-transition-new(slide) {
    		animation-name: slide-in-from-right;
    	}
    }

    html:active-view-transition-type(backwards) {
    	&::view-transition-old(slide) {
    		animation-name: slide-out-to-right;
    	}

    	&::view-transition-new(slide) {
    		animation-name: slide-in-from-left;
    	}
    }

    @keyframes slide-in-from-left {
    	from {
    		translate: -100vw 0;
    	}
    }

    @keyframes slide-in-from-right {
    	from {
    		translate: 100vw 0;
    	}
    }

    @keyframes slide-out-to-left {
    	to {
    		translate: -100vw 0;
    	}
    }

    @keyframes slide-out-to-right {
    	to {
    		translate: 100vw 0;
    	}
    }
    ```

=== "JavaScript"

    ```js
    const backBtn = document.getElementById("backwards");
    const fwdBtn = document.getElementById("forwards");
    const content = document.querySelector("p");

    const first = "Это первый фрагмент содержимого.";
    const second = "Это второй фрагмент содержимого.";

    backBtn.addEventListener("click", changeContent);
    fwdBtn.addEventListener("click", changeContent);

    function changeContent(e) {
    	const type = e.target === backBtn ? "backwards" : "forwards";
    	document.startViewTransition({
    		update() {
    			content.textContent === first
    				? (content.textContent = second)
    				: (content.textContent = first);
    		},
    		types: [type],
    	});
    }
    ```

Кнопки «Назад» и «Вперёд» запускают один и тот же переход, но с разными типами, поэтому анимация идёт в разные стороны.

## Ссылки

-   Псевдокласс [`:active-view-transition-type()`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:active-view-transition-type) <sup><small>MDN</small></sup>
-   [`:active-view-transition`](active-view-transition.md)
-   [`@view-transition`](view-transition-at-rule.md)
-   [`::view-transition-old()`](view-transition-old.md)
-   [`::view-transition-new()`](view-transition-new.md)
