---
description: Тег frameset содержит элементы frame и задаёт разбиение окна браузера на несколько областей
status: deprecated
---

# &lt;frameset&gt;

Тег **`<frameset>`** содержит элементы [`<frame>`](frame.md) и делит окно браузера на несколько областей, в каждой из которых загружается отдельный документ.

!!! error "Не используйте этот элемент"

    Фреймы устарели. Чтобы встроить другую страницу в текущий документ, используйте [`<iframe>`](iframe.md).

## Синтаксис

```html
<frameset cols="..." rows="...">
    <frame src="..." />
</frameset>
```

В документе с фреймами `<frameset>` ставится вместо [`<body>`](body.md).

Закрывающий тег обязателен.

## Атрибуты

`cols`

: Число и размеры колонок набора фреймов.

`rows`

: Число и размеры рядов набора фреймов.

Размеры задают в пикселях, процентах или долях `*`.

Также для этого элемента доступны [универсальные атрибуты](uni-attr.md).

## Спецификации

-   [HTML Living Standard](https://html.spec.whatwg.org/multipage/obsolete.html#frameset)
-   [HTML 4.01](https://www.w3.org/TR/html401/present/frames.html#edef-FRAMESET)

## Описание и примеры

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8" />
        <title>frameset</title>
    </head>
    <frameset rows="45%, 55%">
        <frame
            src="https://example.com/header.html"
        />
        <frame
            src="https://example.com/content.html"
        />
        <noframes>
            <body>
                <p>
                    Ваш браузер не поддерживает
                    фреймы.
                </p>
            </body>
        </noframes>
    </frameset>
</html>
```

## См. также

-   [`<frame>`](frame.md)
-   [`<noframes>`](noframes.md)
-   [`<iframe>`](iframe.md)

## Ссылки

-   Тег [`<frameset>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/frameset) <sup><small>MDN</small></sup>
