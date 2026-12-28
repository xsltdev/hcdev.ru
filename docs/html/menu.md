---
description: Тег menu (от англ. menu — меню) представляет собой семантическую альтернативу неупорядоченному списку ul и описывает перечень команд или пунктов
---

# &lt;menu&gt;

Тег **`<menu>`** _(от англ. **menu** — меню)_ представляет собой семантическую альтернативу [`<ul>`](ul.md). Браузеры и дерево доступности обрабатывают его так же, как неупорядоченный список: это перечень пунктов, каждый из которых задаётся элементом [`<li>`](li.md).

Разница в назначении. [`<ul>`](ul.md) обычно содержит пункты для отображения, а `<menu>` описывает панель команд, которые пользователь может выполнить или активировать.

В ранних версиях спецификации HTML элемент `<menu>` также использовали для контекстных меню. Эта возможность устарела и в текущую спецификацию не входит.

## Демо

<iframe class="interactive is-tabbed-shorter-height" height="200" src="https://interactive-examples.mdn.mozilla.net/pages/tabbed/menu.html" title="MDN Web Docs Interactive Example" loading="lazy" data-readystate="complete"></iframe>

??? info "Интерактивные элементы"

    <div class="col4" markdown="1">

    - [details](details.md)
    - [dialog](dialog.md)
    - [geolocation](geolocation.md)
    - **menu**
    - [summary](summary.md)

    </div>

## Синтаксис

```html
<menu>
    <li>Пункт меню</li>
</menu>
```

Закрывающий тег обязателен.

## Атрибуты

`compact`

: **Не используйте этот атрибут**, так как он устарел: вместо этого используйте CSS. Чтобы получить похожий эффект, можно задать свойству [`line-height`](../css/line-height.md) значение `80%`.

: Логический атрибут, который предлагает отображать список компактно. Толкование зависит от браузера.

Также для этого элемента доступны [универсальные атрибуты](uni-attr.md).

## Спецификации

-   [WHATWG HTML Living Standard](https://html.spec.whatwg.org/multipage/grouping-content.html#the-menu-element)
-   [HTML 5.1](https://www.w3.org/TR/html51/interactive-elements.html#the-menu-element)

## Описание и примеры

### Панель инструментов

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8" />
        <title>menu</title>
        <style>
            menu {
                display: flex;
                list-style: none;
                padding: 0;
                width: 400px;
            }
            li {
                flex-grow: 1;
            }
            button {
                width: 100%;
            }
        </style>
    </head>
    <body>
        <menu>
            <li>
                <button>Копировать</button>
            </li>
            <li>
                <button>Вырезать</button>
            </li>
            <li>
                <button>Вставить</button>
            </li>
        </menu>
    </body>
</html>
```

По поведению такая разметка не отличается от того же набора кнопок внутри [`<ul>`](ul.md).

## Ссылки

-   Тег [`<menu>`](https://developer.mozilla.org/ru/docs/Web/HTML/Element/menu) <sup><small>MDN (рус.)</small></sup>
