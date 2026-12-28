---
description: Тег frame задаёт область, в которой отображается другой HTML-документ, и используется внутри frameset
status: deprecated
---

# &lt;frame&gt;

Тег **`<frame>`** задаёт отдельную область, в которой показывается другой HTML-документ. Элемент размещают внутри [`<frameset>`](frameset.md).

!!! error "Не используйте этот элемент"

    Фреймы ухудшают производительность и доступность, в том числе для программ чтения с экрана. Чтобы встроить другую страницу в документ, используйте [`<iframe>`](iframe.md).

## Синтаксис

```html
<frame src="<адрес>" name="<имя>" />
```

Закрывающий тег не требуется.

## Атрибуты

`src`

: Адрес документа, который отображается во фрейме.

`name`

: Имя фрейма. На него можно ссылаться атрибутом `target` у ссылок.

`noresize`

: Запрещает пользователю менять размер фрейма.

`scrolling`

: Управляет полосой прокрутки: `yes` показывает её всегда, `no` скрывает даже при необходимости. Если атрибут не задан, браузер добавляет прокрутку по необходимости.

`marginheight`

: Высота отступа внутри фрейма.

`marginwidth`

: Ширина отступа внутри фрейма.

`frameborder`

: Задаёт рамку фрейма.

Также для этого элемента доступны [универсальные атрибуты](uni-attr.md).

## Спецификации

-   [HTML Living Standard](https://html.spec.whatwg.org/multipage/obsolete.html#frame)
-   [HTML 4.01](https://www.w3.org/TR/html401/present/frames.html#edef-FRAME)

## Описание и примеры

Документ с фреймами содержит [`<frameset>`](frameset.md) вместо [`<body>`](body.md):

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8" />
        <title>frame</title>
    </head>
    <frameset cols="50%, 50%">
        <frame
            src="https://example.com/page1.html"
        />
        <frame
            src="https://example.com/page2.html"
        />
    </frameset>
</html>
```

Современная замена внутри обычной страницы:

```html
<iframe
    src="https://example.com/page1.html"
    title="Первая страница"
></iframe>
```

## См. также

-   [`<frameset>`](frameset.md)
-   [`<iframe>`](iframe.md)
-   [`<noframes>`](noframes.md)

## Ссылки

-   Тег [`<frame>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/frame) <sup><small>MDN</small></sup>
