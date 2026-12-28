---
description: Функция counter() возвращает строку с текущим значением именованного счётчика.
---

# counter()

Функция **`counter()`** возвращает строку с текущим значением именованного счётчика, если такой счётчик есть.

Обычно `counter()` используют в псевдоэлементах через свойство [`content`](content.md), но теоретически её можно применять везде, где допустима строка `string`.

## Синтаксис

```css
/* Базовое использование */
counter(counter-name);

/* Изменение отображения счётчика */
counter(counter-name, upper-roman);
```

Счётчики сами по себе ничего не отображают. Функции `counter()` и [`counters()`](counters.md) делают их полезными, возвращая заданные автором строки.

### Значения

Функция принимает до двух параметров.

`<counter-name>`

: `<custom-ident>` счётчика — то же чувствительное к регистру имя, что используется в [`counter-reset`](counter-reset.md) и [`counter-increment`](counter-increment.md). Имя не может начинаться с двух дефисов и не может быть `none`, `unset`, `initial` или `inherit`.

`<counter-style>`

: Имя `list-style-type`, имя стиля счётчика или функция `symbols()`. Если параметр опущен, используется `decimal`.

!!!note "Примечание"

	Чтобы объединить значения вложенных счётчиков, используйте функцию `counters()`, у которой есть дополнительный строковый параметр.

## Спецификации

-   [CSS Lists and Counters Module Level 3](https://drafts.csswg.org/css-lists/#counter-functions)
-   [CSS Counter Styles Level 3](https://drafts.csswg.org/css-counter-styles/#extending-css2)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.counter"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <ol>
    	<li></li>
    	<li></li>
    	<li></li>
    </ol>
    ```

=== "CSS"

    ```css
    ol {
    	counter-reset: count;
    }

    li {
    	counter-increment: count;
    }

    li::after {
    	content:
    		"[" counter(count, lower-roman) "] == ["
    		counter(count, lower-alpha) "]";
    }
    ```

Один и тот же счётчик выводится римскими и латинскими строчными обозначениями.

## Ссылки

-   Функция [`counter()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/counter) <sup><small>MDN</small></sup>
-   [`counters()`](counters.md)
-   [`counter-reset`](counter-reset.md)
-   [`counter-increment`](counter-increment.md)
-   [`counter-set`](counter-set.md)
-   [`content`](content.md)
