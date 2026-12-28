---
description: Тег noframes показывает содержимое браузерам, которые не поддерживают фреймы или в которых они отключены
status: deprecated
---

# &lt;noframes&gt;

Тег **`<noframes>`** показывает содержимое браузерам, которые не поддерживают [`<frame>`](frame.md) или в которых фреймы отключены.

Внутрь можно поместить любые элементы, допустимые в теле документа, кроме [`<frameset>`](frameset.md) и [`<frame>`](frame.md). Сообщение о том, что браузер не поддерживает фреймы, допустимо, но лучше дать полноценную версию сайта без фреймов.

!!! error "Не используйте этот элемент"

    Элемент устарел вместе с [`<frame>`](frame.md) и [`<frameset>`](frameset.md). Если нужно встроить другую страницу, используйте [`<iframe>`](iframe.md).

## Синтаксис

```html
<frameset>
    <frame src="..." />
    <noframes>...</noframes>
</frameset>
```

Закрывающий тег обязателен.

## Атрибуты

Для этого элемента доступны [универсальные атрибуты](uni-attr.md).

## Спецификации

-   [HTML Living Standard](https://html.spec.whatwg.org/multipage/obsolete.html#noframes)
-   [HTML 4.01](https://www.w3.org/TR/html401/present/frames.html#edef-NOFRAMES)

## Описание и примеры

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8" />
        <title>noframes</title>
    </head>
    <frameset rows="45%, 55%">
        <frame src="header.html" />
        <frame src="content.html" />
        <noframes>
            <body>
                <p>
                    Похоже, ваш браузер не
                    поддерживает фреймы или они
                    отключены.
                </p>
            </body>
        </noframes>
    </frameset>
</html>
```

## См. также

-   [`<frameset>`](frameset.md)
-   [`<frame>`](frame.md)
-   [`<iframe>`](iframe.md)

## Ссылки

-   Тег [`<noframes>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/noframes) <sup><small>MDN</small></sup>
