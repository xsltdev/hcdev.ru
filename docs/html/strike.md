---
description: Тег strike отображает текст перечёркнутым
status: deprecated
---

# &lt;strike&gt;

Тег **`<strike>`** проводит горизонтальную линию через текст.

!!! error "Не используйте этот элемент"

    Элемент устарел в HTML 4 и объявлен устаревшим в HTML Living Standard. Если текст удалён при правке документа, используйте [`<del>`](del.md). В остальных случаях — [`<s>`](s.md). Для одного лишь оформления подойдёт свойство CSS [`text-decoration`](../css/text-decoration.md).

## Синтаксис

```html
<strike>текст</strike>
```

Закрывающий тег обязателен.

## Атрибуты

Для этого элемента доступны [универсальные атрибуты](uni-attr.md).

## Спецификации

-   [HTML Living Standard](https://html.spec.whatwg.org/multipage/obsolete.html#strike)
-   [HTML 4.01](https://www.w3.org/TR/html401/present/graphics.html#edef-STRIKE)

## Описание и примеры

```html
&lt;strike&gt;:
<strike>Блюдо дня: лосось</strike> РАСПРОДАНО<br />
&lt;s&gt;: <s>Блюдо дня: лосось</s> РАСПРОДАНО
```

## См. также

-   [`<s>`](s.md)
-   [`<del>`](del.md)
-   [`text-decoration`](../css/text-decoration.md)

## Ссылки

-   Тег [`<strike>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/strike) <sup><small>MDN</small></sup>
