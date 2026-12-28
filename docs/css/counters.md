---
description: Функция counters() объединяет значения вложенных счётчиков в одну строку с заданным разделителем.
---

# counters()

Функция **`counters()`** объединяет маркеры при вложенных счётчиках. Она возвращает строку, в которой текущие значения именованных и вложенных счётчиков соединены заданной строкой. Третий необязательный параметр задаёт стиль списка.

Обычно `counters()` используют в псевдоэлементах через свойство [`content`](content.md), но теоретически её можно применять везде, где допустима строка.

У функции две формы: `counters(<name>, <string>)` и `counters(<name>, <string>, <style>)`. Текст собирается из всех счётчиков с данным именем от внешнего к внутреннему и разделяется указанной строкой. По умолчанию стиль — `decimal`.

## Синтаксис

```css
/* Базовое использование: стиль по умолчанию decimal */
counters(counter-name, ".");

/* Изменение отображения счётчика */
counters(counter-name, "-", upper-roman);
```

### Значения

`<counter-name>`

: `<custom-ident>` счётчиков — то же имя, что используется в `counter-reset` и `counter-increment`. Имя не может начинаться с двух дефисов и не может быть `none`, `unset`, `initial` или `inherit`. Для одноразовых встроенных счётчиков в браузерах с поддержкой можно использовать `symbols()`.

`<string>`

: Разделитель. Символы вне латиницы записывают Unicode-последовательностями, например `\000A9` для знака копирайта.

`<counter-style>`

: Имя стиля счётчика или функция `symbols()`. Если опущено, используется `decimal`.

### Возвращаемое значение

Строка со значениями всех счётчиков набора `<counter-name>` в указанном стиле, от внешнего к внутреннему, соединённых разделителем `<string>`.

## Спецификации

-   [CSS Lists and Counters Module Level 3](https://drafts.csswg.org/css-lists/#counter-functions)
-   [CSS Counter Styles Level 3](https://drafts.csswg.org/css-counter-styles/#extending-css2)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.counters"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <ol>
    	<li>
    		<ol>
    			<li></li>
    			<li></li>
    			<li></li>
    		</ol>
    	</li>
    	<li></li>
    	<li></li>
    </ol>
    ```

=== "CSS"

    ```css
    ol {
    	counter-reset: listCounter;
    }

    li {
    	counter-increment: listCounter;
    }

    li::marker {
    	content: counters(listCounter, ".", upper-roman) ") ";
    }

    li::before {
    	content:
    		counters(listCounter, ".") " == "
    		counters(listCounter, ".", lower-roman);
    }
    ```

Вложенные пункты получают составные номера вроде `I.II`.

## Ссылки

-   Функция [`counters()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/counters) <sup><small>MDN</small></sup>
-   [`counter()`](counter.md)
-   [`counter-reset`](counter-reset.md)
-   [`counter-increment`](counter-increment.md)
-   [`counter-set`](counter-set.md)
-   [`content`](content.md)
