---
description: Правило @view-transition включает текущий и целевой документы в переход представления при навигации между документами.
---

# @view-transition

Правило **`@view-transition`** включает текущий и целевой документы в переход представления при навигации между документами.

Чтобы переход между документами сработал, текущий и целевой документы должны быть одного происхождения.

## Синтаксис

```css
@view-transition {
	navigation: auto | none;
	types: none | <custom-ident>#;
}
```

### Дескрипторы

`navigation`

: Ключевое слово, которое задаёт влияние правила на поведение перехода. Возможные значения:

-   `auto` — документ участвует в переходе, если навигация того же происхождения, без межсайтовых перенаправлений, а её `navigationType` равен `traverse`, `push` или `replace`. Для `push` и `replace` навигацию должен начать пользователь взаимодействием с содержимым страницы, а не элемент интерфейса браузера.
-   `none` — документ не участвует в переходе представления.

`types`

: Типы перехода, которые нужно установить для текущего и целевого документов. Возможные значения:

-   `<custom-ident>+` — один или несколько идентификаторов через пробел;
-   `none` — типы не задаются.

## Спецификации

-   [CSS View Transitions Module Level 2](https://drafts.csswg.org/css-view-transitions-2/#view-transition-rule)

## Поддержка браузерами

<bndby-browser-compat feature="css.at-rules.view-transition"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <a href="page-2.html">На следующую страницу</a>
    ```

=== "CSS"

    ```css
    @view-transition {
    	navigation: auto;
    	types: slide;
    }

    @keyframes move-out {
    	from {
    		transform: translateY(0%);
    	}

    	to {
    		transform: translateY(-100%);
    	}
    }

    @keyframes move-in {
    	from {
    		transform: translateY(100%);
    	}

    	to {
    		transform: translateY(0%);
    	}
    }

    ::view-transition-old(root) {
    	animation: 0.4s ease-in both move-out;
    }

    ::view-transition-new(root) {
    	animation: 0.4s ease-in both move-in;
    }
    ```

Правило `@view-transition` нужно указать в CSS и текущего, и целевого документов. Затем анимации применяются к исходящему состоянию через [`::view-transition-old()`](view-transition-old.md) и к входящему через [`::view-transition-new()`](view-transition-new.md). Дескриптор `types: slide` задаёт тип перехода, на который можно опереться в [`:active-view-transition-type()`](active-view-transition-type.md).

## Ссылки

-   Правило [`@view-transition`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@view-transition) <sup><small>MDN</small></sup>
-   [`::view-transition`](view-transition.md)
-   [`::view-transition-new()`](view-transition-new.md)
-   [`::view-transition-old()`](view-transition-old.md)
-   [`::view-transition-group()`](view-transition-group.md)
-   [`::view-transition-image-pair()`](view-transition-image-pair.md)
-   [`:active-view-transition-type()`](active-view-transition-type.md)
