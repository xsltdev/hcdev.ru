---
description: Тег big отображает текст на один уровень крупнее окружающего текста
status: deprecated
---

# &lt;big&gt;

Тег **`<big>`** отображает вложенный текст на один уровень крупнее окружающего: например, размер `medium` становится `large`. Размер ограничен максимальным кеглем, который допускает браузер.

!!! error "Не используйте этот элемент"

    Элемент удалён из спецификации. Для изменения размера шрифта используйте свойство CSS [`font-size`](../css/font-size.md). Если крупный текст обозначает заголовок, важный фрагмент или выделение, подойдут [`<h1>`](h1.md)–[`<h6>`](h6.md), [`<strong>`](strong.md) или [`<mark>`](mark.md).

## Синтаксис

```html
<big>текст</big>
```

Закрывающий тег обязателен.

## Атрибуты

Для этого элемента доступны [универсальные атрибуты](uni-attr.md).

## Спецификации

-   [HTML Living Standard](https://html.spec.whatwg.org/multipage/obsolete.html#big)
-   [HTML 4.01](https://www.w3.org/TR/html401/present/graphics.html#edef-BIG)

## Описание и примеры

Устаревший вариант:

```html
<p>
    Это первое предложение.
    <big>Это предложение набрано более крупно.</big>
</p>
```

Современная замена:

```html
<p>
    Это первое предложение.
    <span class="bigger"
        >Это предложение набрано более крупно.</span
    >
</p>
```

```css
.bigger {
    font-size: larger;
}
```

## См. также

-   [`font-size`](../css/font-size.md)
-   [`<small>`](small.md)
-   [`<font>`](font.md)

## Ссылки

-   Тег [`<big>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/big) <sup><small>MDN</small></sup>
