---
description: Тег search (от англ. search — поиск) задаёт раздел документа или приложения с элементами формы и другим содержимым, связанным с поиском или фильтрацией
---

# &lt;search&gt;

Тег **`<search>`** _(от англ. **search** — поиск)_ задаёт контейнер для частей документа или приложения, в которых находятся элементы формы и другое содержимое, связанное с поиском или фильтрацией.

Элемент семантически обозначает, что внутри него собраны средства поиска: по сайту или приложению, по текущей странице либо по внешнему источнику. Результаты поиска при этом выводятся в основном содержимом страницы. Подсказки и ссылки быстрого поиска можно оставлять внутри `<search>`, потому что они относятся к самой функции поиска.

`<search>` создаёт ориентир `search` для вспомогательных технологий, поэтому атрибут `role="search"` у [`<form>`](form.md) больше не нужен.

## Поддержка браузерами

Элемент поддерживается в Chrome и Edge 118+, Firefox 118+ и Safari 17+. Подробная таблица: [Can I Use](https://caniuse.com/mdn-html_elements_search).

??? info "Секции и заголовки"

    <div class="col4" markdown="1">

    - [address](address.md)
    - [article](article.md)
    - [aside](aside.md)
    - [footer](footer.md)
    - [header](header.md)
    - [h1](h1.md)
    - [h2](h2.md)
    - [h3](h3.md)
    - [h4](h4.md)
    - [h5](h5.md)
    - [h6](h6.md)
    - [hgroup](hgroup.md)
    - [main](main.md)
    - [nav](nav.md)
    - **search**
    - [section](section.md)

    </div>

## Синтаксис

```html
<search>
    <form>
        <label>
            Найти
            <input type="search" name="q" />
        </label>
        <button type="submit">Искать</button>
    </form>
</search>
```

Закрывающий тег обязателен.

## Атрибуты

Для этого элемента доступны [универсальные атрибуты](uni-attr.md).

## Спецификации

-   [WHATWG HTML Living Standard](https://html.spec.whatwg.org/multipage/grouping-content.html#the-search-element)

## Описание и примеры

### Поиск в шапке сайта

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8" />
        <title>search</title>
    </head>
    <body>
        <header>
            <h1>Каталог фильмов</h1>
            <search>
                <form action="./search/">
                    <label for="movie"
                        >Найти фильм</label
                    >
                    <input
                        type="search"
                        id="movie"
                        name="q"
                    />
                    <button type="submit">
                        Искать
                    </button>
                </form>
            </search>
        </header>
    </body>
</html>
```

### Поиск и фильтрация в приложении

Если поиск целиком выполняется скриптом и форма никуда не отправляется, элементы [`<form>`](form.md) и кнопка отправки не обязательны. Элемент `<search>` всё равно полезен: он обозначает назначение блока.

```html
<search>
    <label>
        Найти и отфильтровать
        <input type="search" id="query" />
    </label>
    <label>
        <input type="checkbox" id="exact-only" />
        Только точные совпадения
    </label>
</search>
```

### Несколько блоков поиска

На странице может быть несколько элементов `<search>`. Чтобы их различать, задайте атрибут `title`.

```html
<body>
    <header>
        <h1>Прокат автомобилей</h1>
        <search title="Сайт">...</search>
    </header>
    <main>
        <h2>Доступные автомобили</h2>
        <search title="Автомобили">
            <h3>Фильтр результатов</h3>
            ...
        </search>
        <article>
            <!-- результаты поиска -->
        </article>
    </main>
</body>
```

## Ссылки

-   Тег [`<search>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/search) <sup><small>MDN</small></sup>
