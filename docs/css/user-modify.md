---
description: Свойство user-modify должно было определять, может ли пользователь редактировать содержимое элемента. Свойство устарело, нестандартно и не входит ни в один стандарт.
---

# user-modify

Свойство **`user-modify`** не действует в Firefox. Изначально оно должно было определять, может ли пользователь редактировать содержимое элемента. Свойство устарело, нестандартно и не входит ни в один стандарт. Его заменил HTML-атрибут `contenteditable`.

## Синтаксис

```css
/* Ключевые слова */
user-modify: read-only;
user-modify: read-write;
user-modify: write-only;

/* Общие значения */
user-modify: inherit;
user-modify: initial;
user-modify: revert;
user-modify: unset;
```

### Значения

`read-only`

: Значение по умолчанию. Содержимое доступно только для чтения.

`read-write`

: Пользователь может читать и изменять содержимое.

`read-write-plaintext-only`

: То же, что `read-write`, но форматирование расширенного текста теряется.

`write-only`

: Пользователь может изменять содержимое, но не может его читать.

## Спецификации

Не входит ни в один стандарт.

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.user-modify"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="readwrite">The user is able to change this text.</div>
    ```

=== "CSS"

    ```css
    .readwrite {
    	-moz-user-modify: read-write;
    	-webkit-user-modify: read-write;
    }
    ```

Из-за нестандартности свойства в примере используются префиксы `-moz-user-modify` и `-webkit-user-modify`. Для редактируемого содержимого следует использовать атрибут `contenteditable`.

## Ссылки

-   Свойство [`user-modify`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/user-modify) <sup><small>MDN</small></sup>
-   [`user-select`](user-select.md)
