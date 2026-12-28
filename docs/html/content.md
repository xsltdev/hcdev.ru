---
description: Тег content был точкой вставки в Shadow DOM и относился к устаревшей версии веб-компонентов
status: deprecated
---

# &lt;content&gt;

Тег **`<content>`** относился к устаревшей версии веб-компонентов. Его использовали внутри Shadow DOM как точку вставки содержимого из основного документа. В обычной HTML-разметке элемент не применяли.

!!! error "Не используйте этот элемент"

    `<content>` заменён элементом [`<slot>`](slot.md). Для новых веб-компонентов используйте слоты.

## Синтаксис

```html
<content select="<селектор>"></content>
```

Закрывающий тег обязателен.

## Атрибуты

`select`

: CSS-селектор, который выбирал, какое содержимое хозяина тени попадёт в эту точку вставки.

## Спецификации

Элемент входил в раннюю спецификацию Shadow DOM и удалён из платформы. Актуальная модель описана в стандартах HTML и DOM для [`<slot>`](slot.md).

## Описание и примеры

Устаревший вариант:

```html
<template>
    <h1><content select=".title"></content></h1>
    <div><content></content></div>
</template>
```

Современная замена:

```html
<template>
    <h1><slot name="title"></slot></h1>
    <div><slot></slot></div>
</template>
```

## См. также

-   [`<slot>`](slot.md)
-   [`<template>`](template.md)
-   [`<shadow>`](shadow.md)

## Ссылки

-   Справочник элементов HTML <sup><small>MDN</small></sup>: [`content`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements)
