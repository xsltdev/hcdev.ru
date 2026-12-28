---
description: Тег menuitem описывал команду, которую пользователь мог вызвать из всплывающего или контекстного меню
status: deprecated
---

# &lt;menuitem&gt;

Тег **`<menuitem>`** описывал команду, которую пользователь мог вызвать через всплывающее меню. Сюда относились контекстные меню и меню, привязанные к кнопке.

!!! error "Не используйте этот элемент"

    Элемент устарел и удалён из спецификации. Чтобы сделать своё контекстное меню, обрабатывайте событие `contextmenu` скриптом и показывайте обычную разметку, например [`<menu>`](menu.md) со списком команд.

## Синтаксис

```html
<menuitem label="Команда"></menuitem>
```

## Атрибуты

`label`

: Текст команды.

`icon`

: Адрес значка.

`disabled`

: Делает команду недоступной.

`type`

: Тип пункта: `command`, `checkbox` или `radio`.

`checked`

: Отмечает пункт типа `checkbox` или `radio`.

`radiogroup`

: Имя группы для пунктов `radio`.

`default`

: Помечает команду по умолчанию.

## Спецификации

-   [HTML Living Standard](https://html.spec.whatwg.org/multipage/obsolete.html#menuitem)

## Описание и примеры

Устаревший вариант:

```html
<menu type="context" id="edit-menu">
    <menuitem label="Копировать"></menuitem>
    <menuitem label="Вставить"></menuitem>
</menu>
```

Современный подход — своё меню на HTML, CSS и JavaScript:

```html
<menu id="edit-menu" hidden>
    <li><button type="button">Копировать</button></li>
    <li><button type="button">Вставить</button></li>
</menu>
```

## См. также

-   [`<menu>`](menu.md)
-   [`<button>`](button.md)

## Ссылки

-   Справочник элементов HTML <sup><small>MDN</small></sup>: [`menuitem`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements)
