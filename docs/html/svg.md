---
description: Тег svg задаёт контейнер SVG-графики и позволяет встроить векторный рисунок прямо в HTML-документ
---

# &lt;svg&gt;

Тег **`<svg>`** задаёт новую систему координат и область просмотра для SVG. Это корневой элемент SVG-документа, но его можно вставить и прямо в HTML, чтобы показать векторный рисунок без отдельного файла.

Внутри `<svg>` размещают фигуры, контуры, текст и группы SVG. Размеры области обычно задают атрибутами `width`, `height` и `viewBox`.

## Синтаксис

```html
<svg width="120" height="120" viewBox="0 0 120 120">
    ...
</svg>
```

Закрывающий тег обязателен.

## Атрибуты

`width`

: Ширина области SVG.

`height`

: Высота области SVG.

`viewBox`

: Система координат рисунка: `min-x`, `min-y`, ширина и высота.

`xmlns`

: Пространство имён SVG. В HTML5 его можно не указывать для встроенного `<svg>`.

Также для этого элемента доступны [универсальные атрибуты](uni-attr.md).

## Спецификации

-   [SVG](https://svgwg.org/svg2-draft/struct.html#NewDocument)
-   [HTML Living Standard](https://html.spec.whatwg.org/multipage/embedded-content.html#svg-0)

## Описание и примеры

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8" />
        <title>svg</title>
    </head>
    <body>
        <svg
            width="120"
            height="120"
            viewBox="0 0 120 120"
            role="img"
            aria-label="Круг"
        >
            <circle
                cx="60"
                cy="60"
                r="50"
                fill="#c00"
            />
        </svg>
    </body>
</html>
```

Если рисунок хранится отдельным файлом, его можно подключить через [`<img>`](img.md), [`<object>`](object.md) или [`<iframe>`](iframe.md). Встроенный `<svg>` удобен, когда фигуры нужно стилизовать CSS или менять скриптом.

## Ссылки

-   Тег [`<svg>`](https://developer.mozilla.org/en-US/docs/Web/SVG/Reference/Element/svg) <sup><small>MDN</small></sup>
