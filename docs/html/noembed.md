---
description: Тег noembed задаёт запасное содержимое для браузеров, которые не поддерживают embed или тип встраиваемого содержимого
status: deprecated
---

# &lt;noembed&gt;

Тег **`<noembed>`** — устаревший нестандартный способ показать запасное содержимое браузерам, которые не поддерживают [`<embed>`](embed.md) или тип встраиваемого ресурса.

!!! error "Не используйте этот элемент"

    Элемент устарел в HTML 4.01. Запасное содержимое помещайте между открывающим и закрывающим тегами [`<object>`](object.md).

## Синтаксис

```html
<embed src="..." />
<noembed>запасной текст</noembed>
```

Закрывающий тег обязателен.

## Атрибуты

Для этого элемента доступны [универсальные атрибуты](uni-attr.md).

## Спецификации

-   [HTML Living Standard](https://html.spec.whatwg.org/multipage/obsolete.html#noembed)

## Описание и примеры

```html
<embed
    type="video/webm"
    src="flower.webm"
    width="200"
    height="200"
/>
<noembed>
    <p>Ваш браузер не может показать это видео.</p>
</noembed>
```

Современная замена:

```html
<object data="flower.webm" type="video/webm">
    <p>Ваш браузер не может показать это видео.</p>
</object>
```

## См. также

-   [`<embed>`](embed.md)
-   [`<object>`](object.md)

## Ссылки

-   Тег [`<noembed>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/noembed) <sup><small>MDN</small></sup>
