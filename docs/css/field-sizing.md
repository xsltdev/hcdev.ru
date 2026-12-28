---
description: Свойство field-sizing управляет тем, сохраняют ли поля формы фиксированный размер или подстраиваются под содержимое.
---

# field-sizing

Свойство **`field-sizing`** управляет размером элементов с предпочтительным размером по умолчанию, например элементов управления формой. Оно позволяет перекрыть стандартное поведение и дать полям подстраиваться под содержимое.

Обычно свойство применяют к текстовым [`<input>`](../html/input.md) и [`<textarea>`](../html/textarea.md), чтобы они сжимались по содержимому и росли при вводе текста.

## Синтаксис

```css
/* Ключевые слова */
field-sizing: content;
field-sizing: fixed;

/* Общие значения */
field-sizing: inherit;
field-sizing: initial;
field-sizing: revert;
field-sizing: revert-layer;
field-sizing: unset;
```

### Значения

`content`

: Элемент меняет размер, чтобы вместить содержимое.

`fixed`

: Элемент сохраняет фиксированный размер. Это значение по умолчанию.

## Описание

`field-sizing: content` перекрывает предпочтительный размер полей формы. Текстовые поля сжимаются по содержимому и растут при вводе, пока не достигнут ограничений размера контейнера или CSS. После этого появляется прокрутка.

Значение `content` влияет на такие элементы:

-   поля ввода текста: `email`, `number`, `password`, `search`, `tel`, `text` и `url`. Без минимальной ширины поле будет шириной с текстовый курсор. Поле с `placeholder` рисуется достаточно широким, чтобы показать подсказку. Атрибут `size` на таких полях не действует;
-   поля `file`: размер подстраивается под имя выбранного файла;
-   [`<textarea>`](../html/textarea.md): если рост по ширине ограничен, поле растёт по высоте, а затем показывает полосу прокрутки. Атрибуты `rows` и `cols` не действуют;
-   [`<select>`](../html/select.md): выпадающий список меняет ширину под выбранный пункт; список с `multiple` или `size` показывает все пункты без прокрутки.

Фиксированные `width` и `height` снова задают постоянный размер. Вместе с `field-sizing: content` удобно использовать `min-width` и `max-width`. Атрибут `maxlength` останавливает рост поля, когда достигнут предел символов.

## Спецификации

-   [CSS Form Control Styling Level 1](https://drafts.csswg.org/css-forms-1/#propdef-field-sizing)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.field-sizing"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div>
    	<label for="name">Введите имя:</label>
    	<input type="text" id="name" />
    </div>
    <div>
    	<label for="email">Введите почту:</label>
    	<input type="email" id="email" placeholder="например, a@b.com" />
    </div>
    <div>
    	<label for="tel">Введите телефон:</label>
    	<input type="tel" id="tel" maxlength="15" />
    </div>
    <div>
    	<label for="comment">Введите комментарий:</label>
    	<textarea id="comment">Это комментарий.</textarea>
    </div>
    ```

=== "CSS"

    ```css
    input,
    textarea {
    	field-sizing: content;
    	min-width: 50px;
    	max-width: 350px;
    }

    label {
    	width: 150px;
    	margin-right: 20px;
    	text-align: right;
    }
    ```

Поля меняют размер при вводе и удалении текста, пока не достигнут нижней или верхней границы.

## Ссылки

-   Свойство [`field-sizing`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/field-sizing) <sup><small>MDN</small></sup>
-   [`<input>`](../html/input.md)
-   [`<textarea>`](../html/textarea.md)
-   [`<select>`](../html/select.md)
