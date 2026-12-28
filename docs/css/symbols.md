---
description: Функция symbols() задаёт анонимный стиль счётчика прямо в значении свойства, например list-style.
---

# symbols()

Функция **`symbols()`** позволяет задать стиль счётчика прямо в значении свойств вроде [`list-style`](list-style.md). Это более простой, хотя и менее мощный вариант правила [`@counter-style`](counter-style.md).

В отличие от `@counter-style`, который определяет переиспользуемый стиль счётчика, `symbols()` анонимна: её можно использовать только один раз. Функция принимает строки и изображения. Дескриптор `symbols` у `@counter-style` дополнительно принимает идентификаторы.

## Синтаксис

```css
symbols() = symbols( <symbols-type>? [ <string> | <image> ]+ );
```

### Значения

`<symbols-type>` может быть одним из следующих ключевых слов:

`cyclic`

: Система циклически перебирает заданные значения в порядке определения и возвращается к началу, дойдя до конца.

`numeric`

: Система трактует заданные значения как последовательные разряды позиционной системы счисления.

`alphabetic`

: Система трактует заданные значения как цифры алфавитной системы счисления, похожей на позиционную, но без `0`.

`symbolic`

: Система циклически перебирает значения и на каждом цикле печатает их на один раз больше: один раз на первом цикле, два раза на втором и так далее.

`fixed`

: Система один раз перебирает заданные значения, затем переходит к арабским цифрам.

## Спецификации

-   [CSS Counter Styles Level 3](https://drafts.csswg.org/css-counter-styles/#symbols-function)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.list-style-type.symbols"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <ol>
    	<li>Один</li>
    	<li>Два</li>
    	<li>Три</li>
    	<li>Четыре</li>
    	<li>Пять</li>
    </ol>
    ```

=== "CSS"

    ```css
    ol {
    	list-style: symbols(cyclic "*" "†" "‡");
    }
    ```

Маркеры списка циклически чередуют символы `*`, `†` и `‡`.

## Ссылки

-   Функция [`symbols()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/symbols) <sup><small>MDN</small></sup>
-   [`@counter-style`](counter-style.md)
-   [`list-style`](list-style.md)
-   [`list-style-type`](list-style-type.md)
-   [`counter()`](counter.md)
